Here is a **Kubernetes command cheat sheet** organized by the workflow you have been learning.

# Kubernetes Important Commands

## 1. Minikube

### Start a cluster

```bash
minikube start
```

### Check status

```bash
minikube status
```

### Stop cluster

```bash
minikube stop
```

### Delete cluster

```bash
minikube delete
```

### Open Kubernetes dashboard

```bash
minikube dashboard
```

### Get cluster IP

```bash
minikube ip
```

### Open a Service

```bash
minikube service <service-name> -n <namespace>
```

Example:

```bash
minikube service nginx-service -n demo
```

---

# 2. Cluster Information

### Check Kubernetes client/server versions

```bash
kubectl version
```

### View cluster information

```bash
kubectl cluster-info
```

### List nodes

```bash
kubectl get nodes
```

### Detailed node information

```bash
kubectl describe node <node-name>
```

### List all resources in all namespaces

```bash
kubectl get all -A
```

`-A` means all namespaces.

---

# 3. Namespaces

### List namespaces

```bash
kubectl get namespaces
```

or:

```bash
kubectl get ns
```

### Create namespace

```bash
kubectl create namespace demo
```

### Create from YAML

```bash
kubectl apply -f namespace.yaml
```

### Delete namespace

```bash
kubectl delete namespace demo
```

### List resources inside a namespace

```bash
kubectl get all -n demo
```

---

# 4. YAML Files

### Create or update resources

```bash
kubectl apply -f deployment.yaml
```

### Apply all YAML files in current directory

```bash
kubectl apply -f .
```

### Apply an entire directory

```bash
kubectl apply -f ./k8s/
```

### Validate without applying

```bash
kubectl apply --dry-run=client -f deployment.yaml
```

### See the generated YAML without applying

```bash
kubectl apply --dry-run=client -o yaml -f deployment.yaml
```

### Delete resources defined in a file

```bash
kubectl delete -f deployment.yaml
```

---

# 5. Pods

### List Pods

```bash
kubectl get pods
```

Namespace:

```bash
kubectl get pods -n demo
```

### Detailed Pod information

```bash
kubectl describe pod <pod-name> -n demo
```

### Watch Pods in real time

```bash
kubectl get pods -n demo -w
```

Press:

```text
Ctrl + C
```

to stop watching.

### Get Pod IP and node

```bash
kubectl get pods -o wide -n demo
```

### Get Pod YAML

```bash
kubectl get pod <pod-name> -n demo -o yaml
```

### Delete a Pod

```bash
kubectl delete pod <pod-name> -n demo
```

If managed by a Deployment, the ReplicaSet creates a replacement Pod.

### Run a temporary Pod

```bash
kubectl run test-pod \
  --image=nginx \
  -n demo
```

### Delete temporary Pod

```bash
kubectl delete pod test-pod -n demo
```

---

# 6. Executing Commands Inside Pods

### Open a shell

```bash
kubectl exec -it <pod-name> -n demo -- /bin/bash
```

If Bash is unavailable:

```bash
kubectl exec -it <pod-name> -n demo -- /bin/sh
```

### Run one command

```bash
kubectl exec <pod-name> -n demo -- env
```

### Check an environment variable

```bash
kubectl exec <pod-name> -n demo -- printenv APP_ENV
```

### Test localhost inside the Pod

```bash
kubectl exec <pod-name> -n demo -- curl localhost
```

For a multi-container Pod:

```bash
kubectl exec -it <pod-name> \
  -c <container-name> \
  -n demo -- /bin/sh
```

---

# 7. Logs

### View logs

```bash
kubectl logs <pod-name> -n demo
```

### Follow logs live

```bash
kubectl logs -f <pod-name> -n demo
```

### Logs from a specific container

```bash
kubectl logs <pod-name> \
  -c <container-name> \
  -n demo
```

### Logs from previous crashed container

```bash
kubectl logs <pod-name> \
  --previous \
  -n demo
```

Very useful for:

```text
CrashLoopBackOff
```

---

# 8. Deployments

### List Deployments

```bash
kubectl get deployments -n demo
```

or:

```bash
kubectl get deploy -n demo
```

### Describe Deployment

```bash
kubectl describe deployment nginx-deployment -n demo
```

### Get Deployment YAML

```bash
kubectl get deployment nginx-deployment \
  -n demo \
  -o yaml
```

### Scale manually

```bash
kubectl scale deployment nginx-deployment \
  --replicas=5 \
  -n demo
```

### Check rollout status

```bash
kubectl rollout status deployment/nginx-deployment \
  -n demo
```

### View rollout history

```bash
kubectl rollout history deployment/nginx-deployment \
  -n demo
```

### Roll back

```bash
kubectl rollout undo deployment/nginx-deployment \
  -n demo
```

### Roll back to a specific revision

```bash
kubectl rollout undo deployment/nginx-deployment \
  --to-revision=2 \
  -n demo
```

### Restart a Deployment

```bash
kubectl rollout restart deployment/nginx-deployment \
  -n demo
```

### Pause rollout

```bash
kubectl rollout pause deployment/nginx-deployment \
  -n demo
```

### Resume rollout

```bash
kubectl rollout resume deployment/nginx-deployment \
  -n demo
```

---

# 9. ReplicaSets

### List ReplicaSets

```bash
kubectl get replicasets -n demo
```

or:

```bash
kubectl get rs -n demo
```

### Describe ReplicaSet

```bash
kubectl describe rs <replicaset-name> -n demo
```

Remember:

```text
Deployment
    ↓
ReplicaSet
    ↓
Pods
```

---

# 10. Services

### List Services

```bash
kubectl get services -n demo
```

or:

```bash
kubectl get svc -n demo
```

### Describe Service

```bash
kubectl describe service <service-name> -n demo
```

### Get Service YAML

```bash
kubectl get svc <service-name> \
  -n demo \
  -o yaml
```

### List Endpoints

```bash
kubectl get endpoints -n demo
```

Newer Kubernetes versions may also use:

```bash
kubectl get endpointslices -n demo
```

This helps check whether the Service actually found Pods.

### Open NodePort Service with Minikube

```bash
minikube service <service-name> -n demo
```

---

# 11. ConfigMaps

### List ConfigMaps

```bash
kubectl get configmaps -n demo
```

or:

```bash
kubectl get cm -n demo
```

### View ConfigMap

```bash
kubectl describe configmap app-config -n demo
```

### Get exact data

```bash
kubectl get configmap app-config \
  -n demo \
  -o yaml
```

### Create ConfigMap from literal values

```bash
kubectl create configmap app-config \
  --from-literal=APP_ENV=development \
  -n demo
```

### Create ConfigMap from a file

```bash
kubectl create configmap app-config \
  --from-file=config.properties \
  -n demo
```

---

# 12. Secrets

### List Secrets

```bash
kubectl get secrets -n demo
```

### Describe Secret

```bash
kubectl describe secret app-secret -n demo
```

### Get Secret YAML

```bash
kubectl get secret app-secret \
  -n demo \
  -o yaml
```

### Decode a Secret

```bash
kubectl get secret app-secret \
  -n demo \
  -o jsonpath="{.data.DB_PASSWORD}" | base64 --decode
```

### Create Secret from literal values

```bash
kubectl create secret generic app-secret \
  --from-literal=DB_USERNAME=admin \
  --from-literal=DB_PASSWORD=supersecret \
  -n demo
```

---

# 13. Volumes and PVCs

### List PersistentVolumes

```bash
kubectl get pv
```

### List PersistentVolumeClaims

```bash
kubectl get pvc -n demo
```

### Describe PVC

```bash
kubectl describe pvc <pvc-name> -n demo
```

### Describe PV

```bash
kubectl describe pv <pv-name>
```

Check:

```text
PVC → Bound → PV
```

---

# 14. Ingress

### List Ingresses

```bash
kubectl get ingress -n demo
```

or:

```bash
kubectl get ing -n demo
```

### Describe Ingress

```bash
kubectl describe ingress <ingress-name> -n demo
```

### Get Ingress YAML

```bash
kubectl get ingress <ingress-name> \
  -n demo \
  -o yaml
```

---

# 15. RBAC

## ServiceAccounts

### List ServiceAccounts

```bash
kubectl get serviceaccounts -n demo
```

### Describe ServiceAccount

```bash
kubectl describe serviceaccount developer-sa \
  -n demo
```

---

## Roles

### List Roles

```bash
kubectl get roles -n demo
```

### Describe Role

```bash
kubectl describe role <role-name> -n demo
```

---

## RoleBindings

### List RoleBindings

```bash
kubectl get rolebindings -n demo
```

### Describe RoleBinding

```bash
kubectl describe rolebinding <binding-name> \
  -n demo
```

---

## Check Permissions

### Can the current user perform an action?

```bash
kubectl auth can-i get pods -n demo
```

Example:

```bash
kubectl auth can-i create deployments -n demo
```

### Check a ServiceAccount's permissions

```bash
kubectl auth can-i get pods \
  --as=system:serviceaccount:demo:developer-sa \
  -n demo
```

Example:

```bash
kubectl auth can-i delete pods \
  --as=system:serviceaccount:demo:developer-sa \
  -n demo
```

This is one of the most important RBAC troubleshooting commands.

---

# 16. Health Probes

There is no special command to "run" a probe manually.

You inspect the Pod:

```bash
kubectl describe pod <pod-name> -n demo
```

Look for:

```text
Readiness
Liveness
Startup
```

Check the Pod status:

```bash
kubectl get pods -n demo
```

Example:

```text
READY
1/1  → Ready
0/1  → Not Ready
```

Watch changes:

```bash
kubectl get pods -n demo -w
```

Check probe-related events:

```bash
kubectl get events -n demo
```

---

# 17. Scaling

## Manual Horizontal Scaling

```bash
kubectl scale deployment nginx-deployment \
  --replicas=5 \
  -n demo
```

Verify:

```bash
kubectl get pods -n demo
```

---

## HPA

### List HPAs

```bash
kubectl get hpa -n demo
```

### Describe HPA

```bash
kubectl describe hpa <hpa-name> -n demo
```

### Create HPA

```bash
kubectl autoscale deployment nginx-deployment \
  --cpu-percent=70 \
  --min=2 \
  --max=10 \
  -n demo
```

---

## VPA

### List VPAs

```bash
kubectl get vpa -n demo
```

### Describe VPA

```bash
kubectl describe vpa <vpa-name> -n demo
```

---

# 18. Events

Events are extremely useful for troubleshooting.

### List events

```bash
kubectl get events -n demo
```

### Sort events by time

```bash
kubectl get events \
  --sort-by=.lastTimestamp \
  -n demo
```

### Watch events

```bash
kubectl get events -n demo -w
```

---

# 19. Troubleshooting Flow

When something is wrong:

```text
1. kubectl get
        ↓
2. kubectl describe
        ↓
3. kubectl logs
        ↓
4. kubectl get events
        ↓
5. Check Services
        ↓
6. Check Endpoints
        ↓
7. Check RBAC
```

Example:

```bash
kubectl get pods -n demo
```

```bash
kubectl describe pod <pod-name> -n demo
```

```bash
kubectl logs <pod-name> -n demo
```

```bash
kubectl get events -n demo
```

```bash
kubectl get svc -n demo
```

```bash
kubectl get endpoints -n demo
```

---

# 20. Common Status Troubleshooting

## Pending

```text
Pod
 ↓
Pending
```

Check:

```bash
kubectl describe pod <pod-name> -n demo
```

Common causes:

* Insufficient CPU/memory.
* PVC not bound.
* Scheduling problem.
* Node unavailable.

---

## CrashLoopBackOff

```bash
kubectl logs <pod-name> -n demo
```

Then:

```bash
kubectl logs <pod-name> --previous -n demo
```

Common causes:

* Application crash.
* Wrong environment variable.
* Wrong command.
* Missing Secret.
* Missing ConfigMap.

---

## ImagePullBackOff

Check:

```bash
kubectl describe pod <pod-name> -n demo
```

Common causes:

* Wrong image name.
* Wrong tag.
* Private registry authentication problem.

---

## Running but 0/1 Ready

Check:

```bash
kubectl describe pod <pod-name> -n demo
```

Likely:

* Readiness probe failure.
* Application is not listening on expected port.
* Wrong probe path.

---

## Service Not Reaching Pods

Check:

```bash
kubectl get svc -n demo
```

Then:

```bash
kubectl get endpoints -n demo
```

If the Service has no endpoints, check:

```text
Service selector
        │
        ▼
Pod labels
```

Example:

```yaml
# Service
selector:
  app: nginx
```

must match:

```yaml
# Pod
labels:
  app: nginx
```

---

# 21. Useful Output Formatting

### Get only Pod names

```bash
kubectl get pods -n demo \
  -o custom-columns=NAME:.metadata.name
```

### Get Pod IPs

```bash
kubectl get pods -n demo \
  -o wide
```

### Get a specific field

```bash
kubectl get pod <pod-name> \
  -n demo \
  -o jsonpath="{.status.podIP}"
```

### Output YAML

```bash
kubectl get pod <pod-name> \
  -n demo \
  -o yaml
```

### Output JSON

```bash
kubectl get pod <pod-name> \
  -n demo \
  -o json
```

---

# 22. Labels and Selectors

### List labels

```bash
kubectl get pods -n demo --show-labels
```

### Filter using a label

```bash
kubectl get pods \
  -l app=nginx \
  -n demo
```

### Multiple labels

```bash
kubectl get pods \
  -l app=nginx,environment=production \
  -n demo
```

This is how Deployments and Services find the correct Pods.

---

# 23. Delete Resources

### Delete a Pod

```bash
kubectl delete pod <pod-name> -n demo
```

### Delete Deployment

```bash
kubectl delete deployment nginx-deployment -n demo
```

### Delete Service

```bash
kubectl delete service nginx-service -n demo
```

### Delete all resources in a namespace

```bash
kubectl delete all --all -n demo
```

Be careful: this deletes many resources.

### Delete everything defined in a YAML file

```bash
kubectl delete -f .
```

---

# 24. Contexts

A Kubernetes context tells `kubectl` which cluster and user to use.

### View contexts

```bash
kubectl config get-contexts
```

### View current context

```bash
kubectl config current-context
```

### Switch context

```bash
kubectl config use-context <context-name>
```

Useful when working with:

```text
Minikube
Development Cluster
Production Cluster
```

---

# 25. API Resources

### List all resource types

```bash
kubectl api-resources
```

### Get help

```bash
kubectl explain pod
```

### Explain a field

```bash
kubectl explain pod.spec.containers
```

Example:

```bash
kubectl explain deployment.spec
```

This is very useful for learning YAML without memorizing everything.

---

# 26. The Most Important Commands to Memorize

If you remember only these:

```bash
kubectl get pods -n demo
```

```bash
kubectl describe pod <pod-name> -n demo
```

```bash
kubectl logs <pod-name> -n demo
```

```bash
kubectl exec -it <pod-name> -n demo -- /bin/sh
```

```bash
kubectl apply -f file.yaml
```

```bash
kubectl delete -f file.yaml
```

```bash
kubectl get svc -n demo
```

```bash
kubectl get deployments -n demo
```

```bash
kubectl get events -n demo
```

```bash
kubectl get all -n demo
```

```bash
kubectl scale deployment <name> --replicas=5 -n demo
```

```bash
kubectl rollout status deployment/<name> -n demo
```

```bash
kubectl rollout undo deployment/<name> -n demo
```

```bash
kubectl auth can-i get pods -n demo
```

---

# The Core Kubernetes Workflow

```text
Create YAML
    ↓
kubectl apply -f file.yaml
    ↓
kubectl get resource
    ↓
kubectl describe resource
    ↓
kubectl logs
    ↓
kubectl get events
    ↓
Troubleshoot
    ↓
Modify YAML
    ↓
kubectl apply again
```

The most important mental model is:

> `kubectl apply` declares what you want. Kubernetes controllers continuously compare that desired state with the actual state and work to make them match.
