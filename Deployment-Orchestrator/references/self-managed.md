# Self-managed, PaaS and other

| Target | Release strategies | Notes |
|---|---|---|
| Single VM + Docker Compose | recreate; blue-green behind a reverse proxy | recreate causes brief downtime |
| Docker Swarm | rolling | |
| Own Kubernetes (k3s, kubeadm) | rolling; canary with Argo Rollouts | plan ingress, storage, certificates |
| VMs without containers | rolling in batches with Ansible | systemd units, load balancer drain |
| PaaS (Vercel, Netlify, Render, etc.) | platform-native | skip infrastructure stages it manages |

Any other provider: read its current official docs, list valid compute and release options, and confirm with the user before generating.
