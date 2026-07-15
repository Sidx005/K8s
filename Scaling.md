Here's a concise but complete set of notes covering the scaling concepts you've learned, along with a few essential production concepts that naturally fit here.

# Kubernetes Scaling Notes

## What is Scaling?

Scaling is the process of increasing or decreasing an application's capacity to handle workload.

There are two primary types:

```text
                 Kubernetes Scaling
                        │
        ┌───────────────┴───────────────┐
        │                               │
        ▼                               ▼
 Horizontal Scaling              Vertical Scaling
(Add/Remove Pods)            (Increase CPU/Memory)
```

---

# Horizontal Scaling

**Definition:** Increasing or decreasing the **number of Pods** running an application.

Example:

Before:

```text
Deployment
    │
replicas = 3

Pod1
Pod2
Pod3
```

After scaling:

```text
Deployment
    │
replicas = 5

Pod1
Pod2
Pod3
Pod4
Pod5
```

### How to Scale

Using YAML:

```yaml
spec:
  replicas: 5
```

or

```bash
kubectl scale deployment nginx-deployment \
--replicas=5 \
-n demo
```

### Verification

```bash
kubectl get deployment -n demo

kubectl get pods -n demo
```

### Advantages

* Handles more users.
* No downtime.
* Easy to scale up or down.
* Best for stateless applications.

---

# Vertical Scaling

**Definition:** Increasing the resources available to **each Pod** instead of creating more Pods.

Example:

Before:

```text
Pod

CPU : Default
Memory : Default
```

After:

```text
Pod

CPU : 500m
Memory : 256Mi
```

Example YAML:

```yaml
resources:
  requests:
    cpu: "250m"
    memory: "128Mi"

  limits:
    cpu: "500m"
    memory: "256Mi"
```

Apply:

```bash
kubectl apply -f deployment.yaml
```

---

# Requests vs Limits

## Requests

Minimum resources guaranteed to the Pod.

```yaml
requests:
  cpu: "250m"
  memory: "128Mi"
```

Scheduler ensures these resources are available before placing the Pod on a node.

---

## Limits

Maximum resources the Pod can consume.

```yaml
limits:
  cpu: "500m"
  memory: "256Mi"
```

If the application exceeds:

* CPU → CPU usage is throttled.
* Memory → Container is terminated with **OOMKilled (Out Of Memory)**.

---

# Why Vertical Scaling Creates New Pods

Changing resources modifies the **Pod Template**.

Pods are immutable for important fields like:

* Image
* Resources
* Environment Variables
* Probes
* Volumes
* ServiceAccount

Therefore Kubernetes performs a **Rolling Update**.

Flow:

```text
Deployment Updated
        │
        ▼
New ReplicaSet Created
        │
        ▼
New Pods Created
        │
        ▼
Readiness Probe Passes
        │
        ▼
Old Pods Deleted
```

---

# Rolling Update

A Deployment updates Pods **one at a time** instead of stopping all Pods together.

Example:

```text
Old ReplicaSet
    │
Pod A
Pod B
Pod C

↓

Create New Pod

↓

Wait Until Ready

↓

Delete One Old Pod

↓

Repeat
```

This provides **Zero Downtime Deployments**.

---

# Horizontal Scaling vs Vertical Scaling

| Feature       | Horizontal Scaling     | Vertical Scaling         |
| ------------- | ---------------------- | ------------------------ |
| Changes       | Number of Pods         | CPU & Memory of each Pod |
| Configuration | `replicas`             | `resources`              |
| Downtime      | Usually none           | Causes rolling update    |
| Best For      | Web Applications, APIs | Heavy workloads          |

---

# CPU Units

CPU is measured in **cores**.

| Value | Meaning       |
| ----- | ------------- |
| 1     | One CPU Core  |
| 2     | Two CPU Cores |
| 500m  | 0.5 CPU Core  |
| 250m  | 0.25 CPU Core |
| 100m  | 0.1 CPU Core  |

**m = milliCPU**

Examples:

```text
1000m = 1 CPU

500m = 0.5 CPU

250m = 0.25 CPU

100m = 0.1 CPU
```

Example:

```yaml
cpu: "500m"
```

Means the container can use **half of one CPU core**.

---

# Memory Units

Memory is measured in **bytes**, but Kubernetes commonly uses binary units.

| Unit | Meaning                              |
| ---- | ------------------------------------ |
| Ki   | Kibibyte = 1024 Bytes                |
| Mi   | Mebibyte = 1024 Ki = 1,048,576 Bytes |
| Gi   | Gibibyte = 1024 Mi                   |
| Ti   | Tebibyte = 1024 Gi                   |

Examples:

```text
128Mi ≈ 128 MB

256Mi ≈ 256 MB

1Gi = 1024 Mi

2Gi = 2048 Mi
```

Example:

```yaml
memory: "256Mi"
```

Means approximately **256 MB of RAM**.

> **Note:** `Mi` (Mebibyte) is binary (1024-based), while `MB` is decimal (1000-based). Kubernetes recommends using `Mi` and `Gi`.

---

# CPU Throttling

If a container reaches its CPU limit:

```text
Limit = 500m

Application requests = 700m
```

Kubernetes **slows down (throttles)** the container instead of killing it.

---

# OOMKilled

If a container exceeds its memory limit:

```text
Limit = 256Mi

Application uses = 400Mi
```

Linux terminates the container.

Status:

```text
OOMKilled
```

Deployment creates a replacement Pod if necessary.

---

# Resource Scheduling

The Kubernetes Scheduler uses **requests**, not limits.

Example:

Node Capacity:

```text
CPU : 2

Memory : 4Gi
```

Pod Requests:

```text
CPU : 500m

Memory : 512Mi
```

Scheduler checks whether enough requested resources are available before placing the Pod on the node.

---

# Best Practices

* Always define both **requests** and **limits**.
* Set realistic CPU and memory values based on application usage.
* Use **Horizontal Scaling** for stateless applications (web apps, APIs).
* Avoid assigning unnecessarily high limits, as they waste cluster resources.
* Monitor CPU and memory usage before adjusting resource values.

---

# Commands

Scale manually:

```bash
kubectl scale deployment nginx-deployment --replicas=5 -n demo
```

Watch Pods:

```bash
kubectl get pods -n demo -w
```

Describe Deployment:

```bash
kubectl describe deployment nginx-deployment -n demo
```

Describe Pod Resources:

```bash
kubectl describe pod <pod-name> -n demo
```

View ReplicaSets:

```bash
kubectl get rs -n demo
```

---

# Production Scaling

Manual scaling is mainly used for learning and testing.

In production:

```text
CPU / Memory Metrics
          │
          ▼
Metrics Server
          │
          ▼
Horizontal Pod Autoscaler (HPA)
          │
          ▼
Deployment
          │
          ▼
ReplicaSet
          │
          ▼
Pods
```

HPA automatically increases or decreases the number of Pods based on CPU or memory utilization.

---

# Interview Points

* Horizontal Scaling changes **replica count**.
* Vertical Scaling changes **CPU and Memory**.
* Resource changes trigger a **Rolling Update** because Pods are immutable.
* **Requests** are used by the Scheduler for placement.
* **Limits** cap resource usage at runtime.
* CPU exceeding the limit is **throttled**.
* Memory exceeding the limit results in **OOMKilled**.
* A Deployment performs rolling updates to avoid downtime while replacing Pods.
