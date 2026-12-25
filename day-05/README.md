# Day 5 — Health Checks, Scaling & Security

**Kubernetes 7 Day Challenge | LearnAndBuildWithRutuja | Interview priority: High**

📄 **Download PDF:** [Kubernetes-Series-Day-5.pdf](Kubernetes-Series-Day-5.pdf)

Topics: Liveness, Readiness and Startup probes, HPA, RBAC, Service Accounts, monitoring, taints/tolerations overview.

Hands-on: Add readiness + liveness probes to a Deployment. YAML in [examples/](examples/).

- `deployment-with-probes.yaml` — readiness gatekeeper + liveness doctor
- `hpa.yaml` — auto-scale Pods on CPU
- `rbac.yaml` — Service Account + Role + RoleBinding, least privilege

Tomorrow Day 6: Troubleshooting & CI/CD.
