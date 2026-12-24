# Day 1 — Kubernetes Fundamentals & Architecture

📄 **Download PDF:** [Kubernetes-Series-Day-1.pdf](Kubernetes-Series-Day-1.pdf)

Topics: What is Kubernetes, Docker vs Kubernetes, architecture, Control Plane, Worker Nodes, API Server, Scheduler, Controller Manager, etcd, Kubelet, kube-proxy, Container Runtime. Pod/Deployment/Service basics below are kept as extra foundation.

**Kubernetes 7 Day Challenge | LearnAndBuildWithRutuja**

## Main Topic in Simple Words

Think of a restaurant:

- **Pod** = one cook with one dish. Smallest unit in Kubernetes. Your container runs inside a pod.
- **Deployment** = manager. Tells how many cooks (pods) you want. If one cook leaves, manager brings a new one. Also helps in updates and rollback.
- **Service** = restaurant counter / phone number. Users do not talk to cooks directly. Service gives one stable address and sends traffic to healthy pods.

### Pod

- Smallest deployable unit in Kubernetes
- Usually 1 container in 1 pod (sometimes helper sidecar container)
- Pod gets its own IP, but IP changes when pod restarts
- Pod is temporary — do not depend on one pod forever

### Deployment

- Manages pods for you
- You say `replicas: 3`, Kubernetes keeps 3 pods running
- If a pod crashes, Deployment creates a new pod automatically
- Rolling update: new version comes slowly, old version goes slowly — no downtime
- Rollback: go back to previous version easily

### Service

- Gives stable name and IP to reach pods
- Pods keep changing, Service address stays same
- Load balances traffic between healthy pods
- Types: ClusterIP (inside cluster only), NodePort (node port), LoadBalancer (cloud load balancer)

**Simple flow:**

```
User → Service → Pod 1
              → Pod 2
              → Pod 3
Deployment keeps Pod 1, 2, 3 running
```

---

## Interview Questions — How to Reply

### Q1. What is a Pod?

**Answer:** Pod is the smallest unit in Kubernetes. It wraps one or more containers that share network and storage. In most cases, one pod runs one main container.

### Q2. Why do we need Deployment? Why not create pods directly?

**Answer:** If we create a pod directly and it crashes, nobody recreates it. Deployment manages replicas, self-healing, rolling updates, and rollback. In production we always use Deployment, not bare pods.

### Q3. What is a Service and why is it needed?

**Answer:** Pod IPs change when pods restart. Service gives a stable DNS name and IP, and load balances traffic to healthy pods using label selectors. Users connect to Service, not to individual pods.

### Q4. Deployment vs ReplicaSet — what is the difference?

**Answer:** ReplicaSet only keeps the desired number of pod copies running. Deployment sits above ReplicaSet and adds rolling update and rollback. When we create a Deployment, it creates a ReplicaSet automatically.

### Q5. How does Service know which pods to send traffic to?

**Answer:** By label selector. Service selects pods with matching labels, for example `app: nginx`. Only ready pods receive traffic.

---

## Scenario-Based Question

**Scenario:** Your application has 3 replicas. One pod crashes at 2 AM. What happens? Will users see downtime?

**Answer:**

1. Deployment notices only 2 pods are running, desired is 3
2. Deployment automatically creates 1 new pod
3. Service sends traffic only to the 2 healthy pods meanwhile
4. When new pod is Ready, Service starts sending traffic to it also
5. Users see no downtime because other replicas are serving traffic

**Key point to say in interview:** This is self-healing + high availability. That is why we run multiple replicas in production, never 1.

---

## Important kubectl Commands

```bash
# Apply YAML files
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml

# See pods, deployment, service
kubectl get pods
kubectl get deployment
kubectl get svc

# See full details
kubectl describe pod <pod-name>
kubectl describe deployment <deployment-name>

# See logs
kubectl logs <pod-name>

# Scale replicas
kubectl scale deployment nginx-deployment --replicas=5

# Rollout status and rollback
kubectl rollout status deployment/nginx-deployment
kubectl rollout undo deployment/nginx-deployment

# Delete
kubectl delete -f deployment.yaml
kubectl delete -f service.yaml
```

---

## YAML Examples

See [examples/deployment.yaml](examples/deployment.yaml) and [examples/service.yaml](examples/service.yaml).

---

## Day 1 Summary

- Pod runs your container
- Deployment keeps desired replicas, updates, rollback
- Service gives stable address and load balances traffic

**Tomorrow Day 2:** ReplicaSet, Namespace, Labels
