# Day 2 — ReplicaSet, Namespace, Labels

**Kubernetes 7 Day Challenge | LearnAndBuildWithRutuja**

## Main Topic in Simple Words

Think of a big office building:

- **ReplicaSet** = supervisor who counts copies. You say "I want 3 copies of my app pod" — ReplicaSet keeps exactly 3 running. One pod dies, it creates a new one.
- **Namespace** = separate rooms in the building. `dev`, `test`, `prod` teams work in their own room, same cluster, no mixing.
- **Labels** = name tags / stickers on pods, like `app: nginx`, `env: prod`. Kubernetes uses labels to find and group pods.

### ReplicaSet

- Keeps the desired number of pod copies (replicas) running
- Finds its pods by label selector
- If a pod crashes or is deleted, ReplicaSet creates a replacement
- In real work you do not create ReplicaSet directly — Deployment creates and manages it for you
- Deployment adds rolling update + rollback on top of ReplicaSet

### Namespace

- Logical separation inside one cluster — not a separate cluster
- Common namespaces: `default`, `kube-system`, `dev`, `staging`, `prod`
- Same app name can exist in two namespaces without clash
- Helps with access control (RBAC) and resource limits per team/environment
- Some things are cluster-wide, not in a namespace: Node, PersistentVolume, Namespace itself

### Labels and Selectors

- Labels are key-value tags: `app: nginx`, `tier: frontend`, `env: prod`
- Selector is how you ask: "give me pods where `app=nginx`"
- Service uses selector to send traffic to the right pods
- ReplicaSet/Deployment uses selector to know which pods it owns
- Annotations are different: extra info for tools/people, not used for selection

**Simple flow:**

```
Deployment → creates ReplicaSet → keeps 3 Pods (label app: nginx)
Service selector app: nginx → sends traffic to those 3 pods
All of this sits inside one Namespace, e.g. prod
```

---

## Interview Questions — How to Reply

### Q1. What is a ReplicaSet?
**Answer:** ReplicaSet ensures a specified number of pod replicas are running at all times. If a pod fails, it creates a new one. In practice, Deployment manages ReplicaSets for us.

### Q2. Deployment vs ReplicaSet?
**Answer:** ReplicaSet only maintains replica count. Deployment sits above it and provides rolling updates, rollback, and revision history. When we update a Deployment, it creates a new ReplicaSet and scales the old one down.

### Q3. What is a Namespace? Why use it?
**Answer:** Namespace is a virtual partition inside a cluster to separate environments or teams — dev, test, prod. It helps with organization, access control, and resource quotas, without needing separate clusters.

### Q4. What are Labels and Selectors?
**Answer:** Labels are key-value tags on objects. Selectors query objects by those labels. Service and ReplicaSet both use selectors to find the correct pods.

### Q5. Labels vs Annotations?
**Answer:** Labels are used for identification and selection. Annotations store extra metadata, like build number or owner email, and are not used by selectors.

---

## Scenario-Based Question

**Scenario:** Your Service is running, pods are Running, but users get no response. What will you check first?

**Answer:**
1. Check Service selector vs pod labels — one spelling mismatch like `app: ngnix` means Service finds zero pods
2. Run `kubectl get endpoints <service>` — if endpoints is empty, selector is not matching any ready pod
3. Check pods are in the same namespace as the Service — Service only selects pods in its own namespace
4. Check pod readiness — not-ready pods are removed from endpoints

**Key point to say in interview:** Most "Service not working" issues are label/selector mismatch or wrong namespace, not the app itself.

---

## Important kubectl Commands

```bash
# ReplicaSet
kubectl get rs
kubectl describe rs <replicaset-name>

# Namespace
kubectl get namespaces
kubectl create namespace dev
kubectl get pods -n dev
kubectl get pods --all-namespaces   # or -A
kubectl config set-context --current --namespace=dev

# Labels and selectors
kubectl get pods --show-labels
kubectl get pods -l app=nginx
kubectl label pod <pod-name> env=prod
kubectl label pod <pod-name> env-     # remove label

# Check Service endpoints (scenario debug)
kubectl get endpoints <service-name>
```

---

## YAML Examples

See [examples/namespace.yaml](examples/namespace.yaml) and [examples/deployment-with-labels.yaml](examples/deployment-with-labels.yaml). Note: no separate ReplicaSet YAML — Deployment creates it automatically. Run `kubectl get rs` after applying to see it.

---

## Day 2 Summary

- ReplicaSet keeps exact pod copies running; Deployment manages it
- Namespace separates dev/test/prod inside one cluster
- Labels + selectors connect Service and ReplicaSet to the right pods

**Tomorrow Day 3:** ConfigMap, Secret, Environment Variables
