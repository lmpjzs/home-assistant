# Home Assistant — L7_EKS

Container Core (sem Supervisor/add-ons) no MicroK8s, GitOps via ArgoCD.

- Image: `ghcr.io/home-assistant/home-assistant:2026.8.2`
- UI: http://192.168.1.215:8123
- Config PVC: `home-assistant-config-pvc` (10Gi, `microk8s-hostpath-immediate`)
- Path Argo: `k8s/` · branch `main`

ESPHome / ESPectre não entram neste repo. Core não tem add-ons; ESPHome seria outro deploy.
