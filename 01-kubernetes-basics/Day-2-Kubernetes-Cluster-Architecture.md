# Day 2 — Kubernetes Cluster Architecture

## Objective

Understand the fundamental architecture of a Kubernetes cluster and the responsibility of its major components.

By the end of this topic, you should be able to:

- Explain what Kubernetes is.
- Explain desired state, actual state, and reconciliation.
- Differentiate Control Plane and Worker Node components.
- Explain the responsibility of API Server, etcd, Controller Manager, Scheduler, kubelet, and Container Runtime.
- Explain the high-level lifecycle of a Pod.
- Explain the difference between Scheduler and kubelet.
- Explain the basic Kubernetes API request flow.

---

# 1. What is Kubernetes?

Kubernetes is a **declarative, API-driven container orchestration platform**.

Instead of manually managing individual application instances, users define the desired state of their workloads. Kubernetes continuously observes the cluster and works to make the actual state match the desired state.

The fundamental Kubernetes model is:

```text
Desired State
      |
      v
    Observe
      |
      v
Compare Desired vs Actual
      |
      v
  Reconcile
      |
      v
 Actual State
```

## Key principle

> Kubernetes continuously works to reconcile the actual state of the cluster with the desired state defined by the user.

---

# 2. Kubernetes Cluster

A Kubernetes cluster consists primarily of:

```text
                  Kubernetes Cluster
                         |
             +-----------+-----------+
             |                       |
        Control Plane            Worker Nodes
             |                       |
       +-----+------+          +-----+-----+
       |     |      |          |           |
      API   etcd Scheduler   kubelet    Pods
     Server
       |
  Controllers
```

## Control Plane

The Control Plane manages the Kubernetes cluster.

Major components:

- API Server
- etcd
- Scheduler
- Controller Manager

## Worker Node

Worker Nodes run application workloads.

Major components:

- kubelet
- Container Runtime
- Networking components
- Pods

---

# 3. API Server

The **Kubernetes API Server** is the central API entry point for the cluster.

Clients such as `kubectl` communicate with Kubernetes through the API Server.

```text
kubectl
   |
   v
API Server
```

The API Server processes Kubernetes API requests.

At a simplified level, request processing includes:

```text
Authentication
      |
      v
Authorization
      |
      v
Admission
      |
      v
Validation
      |
      v
Persistence
```

### Authentication

Answers:

> **Who are you?**

### Authorization

Answers:

> **What are you allowed to do?**

If a user is authenticated but does not have permission to create Pods:

```text
kubectl
   |
   v
API Server
   |
   +--> Authentication  OK
   |
   +--> Authorization   DENIED
   |
   v
Request rejected
```

The request does not proceed to the controllers, scheduler, kubelet, or container runtime.

---

# 4. etcd

**etcd** is the distributed key-value store used to persist Kubernetes cluster state.

Examples of Kubernetes state persisted through the API Server include:

- Pods
- Deployments
- ReplicaSets
- Services
- ConfigMaps
- Secrets
- Nodes
- RBAC objects
- Other Kubernetes object state

## What etcd does NOT store

etcd does not store application data such as:

```text
- Application database records
- Container images
- Container filesystem contents
- Application logs
```

For example:

```text
etcd
 |
 +--> Kubernetes cluster state

PostgreSQL / MongoDB / other database
 |
 +--> Application data
```

Because etcd contains critical cluster state, backup and recovery of etcd is an important Kubernetes administration responsibility.

---

# 5. Scheduler

The Kubernetes Scheduler selects a suitable worker node for a Pod that does not yet have a node assignment.

The Scheduler can consider:

- Resource requests
- Node selectors
- Node affinity and anti-affinity
- Taints and tolerations
- Topology constraints
- Other scheduling requirements

Conceptually:

```text
Pending Pod
    |
    v
Scheduler
    |
    v
Filtering
    |
    v
Feasible Nodes
    |
    v
Scoring
    |
    v
Selected Node
```

## Important distinction

> **Scheduler decides WHERE a Pod should run.**

The Scheduler does **not** start the container.

---

# 6. Controller Manager

The **kube-controller-manager** runs multiple Kubernetes controllers.

Controllers continuously observe Kubernetes objects and reconcile desired state with actual state.

Examples include:

- Deployment Controller
- ReplicaSet Controller
- Node Controller
- Job Controller

A useful mental model is:

```text
Desired State
      |
      v
Controller observes
      |
      v
Compare with actual state
      |
      v
Take corrective action
      |
      v
Observe again
```

## Example

If a Deployment requests:

```text
replicas = 3
```

but only two Pods are running:

```text
Desired = 3
Actual  = 2
```

The relevant controller detects the difference and works to restore the desired number of replicas.

---

# 7. Deployment → ReplicaSet → Pods

A Deployment normally manages a ReplicaSet, which manages Pods.

```text
Deployment
     |
     v
ReplicaSet
     |
     v
Pods
```

For example:

```text
Deployment
replicas: 3
     |
     v
ReplicaSet
     |
     +---- Pod 1
     +---- Pod 2
     +---- Pod 3
```

If a Pod disappears, the ReplicaSet controller works to restore the desired number of Pods.

---

# 8. kubelet

The **kubelet** is the Kubernetes node agent.

It runs on each worker node and works to ensure that Pods assigned to that node are running according to their specifications.

The kubelet communicates with the Kubernetes API Server and reports node and Pod status.

```text
API Server
     ^
     |
   kubelet
     |
     v
Container Runtime
```

## Important distinction

> **Scheduler decides WHERE the Pod should run.**

> **kubelet makes sure the assigned Pod runs on its node.**

The kubelet does not decide which node a Pod should run on.

---

# 9. Container Runtime

The Container Runtime is responsible for managing the actual container lifecycle.

Kubernetes communicates with the runtime through the **Container Runtime Interface (CRI)**.

Common Kubernetes container runtimes include:

- containerd
- CRI-O

High-level flow:

```text
kubelet
   |
  CRI
   |
   v
Container Runtime
   |
   v
Container
```

The runtime performs the actual container lifecycle operations.

---

# 10. Kubernetes Request Flow

Consider:

```bash
kubectl create deployment nginx --image=nginx --replicas=3
```

A simplified high-level flow is:

```text
                         kubectl
                            |
                            | API request
                            v
                       API Server
                            |
              +-------------+-------------+
              |             |             |
              v             v             v
        Authentication  Authorization  Admission
                            |
                            v
                         Validation
                            |
                            v
                           etcd
                            |
                            v
                       Controllers
                            |
                            v
                       Pod Objects
                            |
                            v
                        Scheduler
                            |
                            v
                       Selected Node
                            |
                            v
                          kubelet
                            |
                           CRI
                            |
                            v
                   Container Runtime
                            |
                            v
                      Containers / Pod
```

## Important architectural point

The components should not be imagined as a simple linear pipeline where one component directly calls the next.

A more accurate mental model is that Kubernetes components communicate through the Kubernetes API and independently observe and reconcile cluster state.

For example:

```text
                    API Server
                 /      |       \
                /       |        \
               v        v         v
          Controllers Scheduler  kubelet
               |         |         |
               +---------+---------+
                         |
                    Cluster State
```

---

# 11. Desired State and Reconciliation

Suppose a Deployment requests:

```text
replicas = 3
```

Initially:

```text
Desired = 3
Actual  = 3
```

If one Pod fails:

```text
Desired = 3
Actual  = 2
```

The relevant controller detects the difference and takes corrective action.

Eventually:

```text
Desired = 3
Actual  = 3
```

This continuous reconciliation is one of the most important concepts in Kubernetes.

---

# 12. Scheduler vs kubelet

This distinction should be clearly understood.

```text
Scheduler
    |
    +--> WHERE should the Pod run?

kubelet
    |
    +--> Make sure the assigned Pod runs on this node.
```

---

# 13. kubectl vs API Server

```text
kubectl
    |
    +--> Client used to interact with Kubernetes

API Server
    |
    +--> Central Kubernetes API entry point
```

Normally:

```text
kubectl → API Server
```

not:

```text
kubectl → kubelet
```

---

# 14. Trainer Analogy — Railway System

A useful beginner-friendly analogy:

```text
API Server        = Station Master
etcd              = Secure Record Room
Controller Manager= Operational Departments
Scheduler         = Decides the appropriate track
kubelet           = Local Operations Manager
Container Runtime = Executes the workload
Networking        = Communication System
Pod               = Train / Workload
```

The analogy should be used to introduce the architecture, followed by the actual technical responsibilities.

---

# 15. Trainer Questions

## Question 1 — What is Kubernetes?

Expected concepts:

- Declarative
- API-driven
- Container orchestration
- Desired state
- Reconciliation

## Question 2 — What is the difference between Scheduler and kubelet?

Expected answer:

> Scheduler decides WHERE the Pod should run. kubelet ensures the assigned Pod runs on that node.

## Question 3 — What happens if one of three Pods disappears?

Expected concept:

```text
Desired = 3
Actual = 2
     |
     v
Controller detects difference
     |
     v
Replacement Pod is created
```

## Question 4 — Why is etcd important?

Expected concept:

> etcd persistently stores Kubernetes cluster state so the control plane can retain its state across component restarts.

## Question 5 — Does Scheduler create containers?

Expected answer:

> No. Scheduler selects a suitable node for the Pod. kubelet and the container runtime are responsible for getting the workload running on that node.

## Question 6 — Does kubectl communicate directly with kubelet?

Expected answer:

> Normally no. kubectl communicates with the Kubernetes API Server.

---

# 16. Day 2 Learning Outcome

After completing this topic, I should be able to explain:

```text
What is Kubernetes?
        |
        v
Desired State
        |
        v
Reconciliation
        |
        v
Control Plane
        |
        +--> API Server
        +--> etcd
        +--> Controller Manager
        +--> Scheduler
        |
        v
Worker Node
        |
        +--> kubelet
        +--> Container Runtime
        +--> Networking
        +--> Pods
```

The most important mental model is:

> **Desired State → Observe → Reconcile → Actual State**

---

# 17. Hands-on Lab — To Be Added

The hands-on portion will be added once the single-node Kubernetes lab environment is available.

Planned exercises:

1. Check cluster information.
2. Inspect nodes.
3. Create an nginx Deployment.
4. Observe Deployment → ReplicaSet → Pod.
5. Observe Pod-to-node assignment.
6. Inspect scheduling events.
7. Scale the Deployment.
8. Delete a Pod.
9. Observe Kubernetes recreate the Pod.
10. Document the observed reconciliation behavior.

This will become the practical portion of Day 2.
