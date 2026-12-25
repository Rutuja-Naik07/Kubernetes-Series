# Day 4 — Configuration & Storage

**Kubernetes 7 Day Challenge | LearnAndBuildWithRutuja | Interview priority: Medium–High**

📄 **Download PDF:** [Kubernetes-Series-Day-4.pdf](Kubernetes-Series-Day-4.pdf)

Topics: ConfigMaps, Secrets, environment variables, Persistent Volumes (PV), Persistent Volume Claims (PVC), Storage Classes, Namespaces, resource requests and limits.

Hands-on: Create a ConfigMap and inject it into a Pod. YAML in [examples/](examples/).

- `configmap.yaml` — normal settings (notice board)
- `secret.yaml` — placeholder only, never commit real secrets to Git
- `pvc.yaml` — storage request slip (5Gi)
- `pod-with-config.yaml` — Pod using ConfigMap env vars, PVC volume, requests/limits
- `namespace.yaml` — separate room for the app

Tomorrow Day 5: Health Checks, Scaling & Security.
