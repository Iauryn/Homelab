# Khue's Homelab

**[Features](#features) • [Documentation](LINK HERE)**

This project utilizes [Infrastructure as ](https://en.wikipedia.org/wiki/Infrastructure_as) and to services in my homelab.
It can be used as a highly customizable framework to build your own homelab.

## Overview

Project status: **BETA**

I've been using it to self-host personal apps for a few years now,
but it's not stable yet. Expect breaking changes during upgrades.
More information can be found in [the roadmap](#roadmap) below.

### Hardware

![Hardware](https://user-images.githubusercontent.com/27996771/98970963-25137200-2543-11eb-8f2d-f9a2d45756ef.JPG)

- 4 × NEC SFF `PC-MK26ECZDR` (Japanese version of the ThinkCentre M700):
    - CPU: `Intel Core i5-6600T @ 2.70GHz`
    - RAM: `16GB`
    - SSD: `128GB`
- TP-Link `TL-SG108` switch:
    - Ports: `8`
    - Speed: `1000Mbps`

And yes, I'm still using these 10-year-old mini PCs in 2026.
You don't need much to self-host :)

<!-- also fuck RAM prices in 2026, man T_T -->

### Features

- [x] Common applications: Forgejo, Immich, OpenCloud, Matrix...
- [x] Automated bare metal provisioning with PXE boot
- [x] Automated Kubernetes installation and management
- [x] Installing and managing applications using GitOps
- [x] Automatic OS rolling upgrade
- [x] Automated version update (with approval)
- [x] Modular architecture, easy to add or remove features/components
- [x] Automated certificate management
- [x] Automatically update DNS records for exposed services
- [x] VPN (Tailscale or WireGuard)
- [x] Expose services to the internet securely with [Cloudflare Tunnel](https://www.cloudflare.com/products/tunnel/)
- [x] CI/CD platform
- [x] Private container registry
- [x] Distributed storage
- [x] Support multiple environments (staging, production)
- [x] Monitoring and alerting
- [x] Automated backup and restore
- [x] Single sign-on
- [x] Infrastructure testing

Some demo videos and screenshots are shown here.
They can't capture all the project's features, but they are sufficient to get a concept of it.

| Demo |
| :---: |
| [![][deploy-demo]](https://asciinema.org/a/WrdDw8KMutQUgqvD?speed=2&idleTimeLimit=1) |
| Deploy with a single command (after updating the configuration files) |
| [![][pxe-demo]](https://www.youtube.com/watch?v=y-d7btNNAT8) |
| PXE boot |
| [![][kiali-demo]][kiali-demo] |
| Observe network traffic with [Kiali](https://kiali.io) |
| [![][glance-demo]][glance-demo] |
| Home dashboard powered by [Glance](https://github.com/glanceapp/glance) |
| [![][grafana-demo]][grafana-demo] |
| Monitoring dashboard powered by [Grafana](https://grafana.com) |
| [![][forgejo-demo]][forgejo-demo] |
| Git server powered by [Forgejo](https://forgejo.org) |
| [![][forgejo-actions-demo]][forgejo-actions-demo] |
| Continuous integration with [Forgejo Actions](https://forgejo.org/docs/latest/user/actions/) |
| [![][matrix-demo]][matrix-demo] |
| [Matrix](https://matrix.org/) chat (FluffyChat UI) |
| [![][immich-demo]][immich-demo] |
| Photo library powered by [Immich](https://immich.app) |
| [![][opencloud-demo]][opencloud-demo] |
| File storage powered by [OpenCloud](https://opencloud.eu) |
| [![][zot-demo]][zot-demo] |
| Container registry powered by [Zot](https://zotregistry.dev) |
| [![][argocd-demo]][argocd-demo] |
| Continuous deployment with [ArgoCD](https://argoproj.github.io/cd) |
| [![][kanidm-demo]][kanidm-demo] |
| Single sign-on powered by [Kanidm](https://kanidm.com) |
| [![][alert-demo]][alert-demo] |
| [ntfy](https://ntfy.sh) displaying received alerts |

[deploy-demo]: https://raw.githubusercontent.com/khuedoan/public/master/homelab/deployment-demo.jpg
[pxe-demo]: https://user-images.githubusercontent.com/27996771/157303477-df2e7410-8f02-4648-a86c-71e6b7e89e35.png
[kiali-demo]: https://raw.githubusercontent.com/khuedoan/public/master/homelab/kiali-traffic.jpg
[forgejo-demo]: https://raw.githubusercontent.com/khuedoan/public/master/homelab/forgejo-repository.jpg
[forgejo-actions-demo]: https://raw.githubusercontent.com/khuedoan/public/master/homelab/forgejo-actions.png
[immich-demo]: https://raw.githubusercontent.com/khuedoan/public/master/homelab/immich-photos.jpg
[opencloud-demo]: https://raw.githubusercontent.com/khuedoan/public/master/homelab/opencloud-files.jpg
[zot-demo]: https://raw.githubusercontent.com/khuedoan/public/master/homelab/zot-artifact.jpg
[glance-demo]: https://raw.githubusercontent.com/khuedoan/public/master/homelab/glance-home.png
[grafana-demo]: https://github.com/khuedoan/homelab/assets/27996771/ad937b26-e9bc-4761-83ae-1c7f512ea97f
[matrix-demo]: https://raw.githubusercontent.com/khuedoan/public/master/homelab/fluffychat-messages.jpg
[argocd-demo]: https://github.com/khuedoan/homelab/assets/27996771/527e2529-4fe1-4664-ab8a-b9eb3c492d20
[kanidm-demo]: https://raw.githubusercontent.com/khuedoan/public/master/homelab/kanidm-applications.jpg
[alert-demo]: https://github.com/khuedoan/homelab/assets/27996771/c922f755-e911-4ca0-9d4a-6e552d387f18

### Tech stack

<table>
    <tr>
        <th>Logo</th>
        <th>Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><img width="32" src="https://avatars.githubusercontent.com/u/30269780"></td>
        <td><a href="https://argo-cd.readthedocs.io">Argo CD</a></td>
        <td>GitOps tool built to deploy applications to Kubernetes</td>
    </tr>
    <tr>
        <td><img width="32" src="https://github.com/jetstack/cert-manager/raw/master/logo/logo.png"></td>
        <td><a href="https://cert-manager.io">cert-manager</a></td>
        <td>Cloud native certificate management</td>
    </tr>
    <tr>
        <td><img width="32" src="https://avatars.githubusercontent.com/u/314135?s=200&v=4"></td>
        <td><a href="https://www.cloudflare.com">Cloudflare</a></td>
        <td>DNS, Tunnel and R2 for OpenTofu state</td>
    </tr>
    <tr>
        <td><img width="32" src="https://github.com/kubernetes-sigs/external-dns/raw/master/docs/img/external-dns.png"></td>
        <td><a href="https://github.com/kubernetes-sigs/external-dns">ExternalDNS</a></td>
        <td>Synchronizes exposed Kubernetes Services and HTTPRoutes with DNS providers</td>
    </tr>
    <tr>
        <td><img width="32" src="https://forgejo.org/favicon.svg"></td>
        <td><a href="https://forgejo.org">Forgejo</a></td>
        <td>Self-hosted Git service and CI</td>
    </tr>
    <tr>
        <td><img width="32" src="https://go.dev/images/go-logo-blue.svg"></td>
        <td><a href="https://go.dev">Go</a></td>
        <td>Infrastructure tests with Go</td>
    </tr>
    <tr>
        <td><img width="32" src="https://grafana.com/static/img/menu/grafana2.svg"></td>
        <td><a href="https://grafana.com">Grafana</a></td>
        <td>Observability platform</td>
    </tr>
    <tr>
        <td><img width="32" src="https://helm.sh/img/helm.svg"></td>
        <td><a href="https://helm.sh">Helm</a></td>
        <td>The package manager for Kubernetes</td>
    </tr>
    <tr>
        <td><img width="32" src="https://istio.io/latest/favicons/android-192x192.png"></td>
        <td><a href="https://istio.io">Istio</a></td>
        <td>Kubernetes service mesh and gateway</td>
    </tr>
    <tr>
        <td><img width="32" src="https://avatars.githubusercontent.com/u/49319725"></td>
        <td><a href="https://k3s.io">K3s</a></td>
        <td>Lightweight distribution of Kubernetes</td>
    </tr>
    <tr>
        <td><img width="32" src="https://kanidm.com/images/logo.svg"></td>
        <td><a href="https://kanidm.com">Kanidm</a></td>
        <td>Modern and simple identity management platform</td>
    </tr>
    <tr>
        <td><img width="32" src="https://kube-vip.io/images/kube-vip.png"></td>
        <td><a href="https://kube-vip.io">kube-vip</a></td>
        <td>Provides virtual IPs and load balancer for the Kubernetes API and Services</td>
    </tr>
    <tr>
        <td><img width="32" src="https://avatars.githubusercontent.com/u/13629408"></td>
        <td><a href="https://kubernetes.io">Kubernetes</a></td>
        <td>Container-orchestration system, the backbone of this project</td>
    </tr>
    <tr>
        <td><img width="32" src="https://github.com/grafana/loki/blob/main/docs/sources/logo.png?raw=true"></td>
        <td><a href="https://grafana.com/oss/loki">Loki</a></td>
        <td>Log aggregation system</td>
    </tr>
    <tr>
        <td><img width="32" src="https://raw.githubusercontent.com/NixOS/nixos-artwork/refs/heads/master/logo/nix-snowflake-colours.svg"></td>
        <td><a href="https://nixos.org">NixOS / Nix</a></td>
        <td>Base OS and convenient development shell</td>
    </tr>
    <tr>
        <td><img width="32" src="https://github.com/user-attachments/assets/41cabf10-213b-4099-aa0c-d711cdab2ed6"></td>
        <td><a href="https://github.com/khuedoan/nixie">Nixie</a></td>
        <td>Open-source bare metal provisioning engine for NixOS</td>
    </tr>
    <tr>
        <td><img width="32" src="https://openbao.org/img/favicon.svg"></td>
        <td><a href="https://openbao.org">OpenBao</a></td>
        <td>Secrets management</td>
    </tr>
    <tr>
        <td><img width="32" src="https://raw.githubusercontent.com/opentofu/brand-artifacts/main/favicon/android-chrome-192x192.png"></td>
        <td><a href="https://opentofu.org">OpenTofu</a></td>
        <td>Open-source Infrastructure as Code</td>
    </tr>
    <tr>
        <td><img width="32" src="https://avatars.githubusercontent.com/u/3380462"></td>
        <td><a href="https://prometheus.io">Prometheus</a></td>
        <td>Systems monitoring and alerting toolkit</td>
    </tr>
    <tr>
        <td><img width="32" src="https://docs.renovatebot.com/assets/images/logo.png"></td>
        <td><a href="https://www.whitesourcesoftware.com/free-developer-tools/renovate">Renovate</a></td>
        <td>Automatically update dependencies</td>
    </tr>
    <tr>
        <td><img width="32" src="https://raw.githubusercontent.com/rook/artwork/master/logo/blue.svg"></td>
        <td><a href="https://rook.io">Rook Ceph</a></td>
        <td>Cloud-Native Storage for Kubernetes</td>
    </tr>
    <tr>
        <td><img width="32" src="https://docs.terragrunt.com/favicon.svg"></td>
        <td><a href="https://terragrunt.gruntwork.io">Terragrunt</a></td>
        <td>Coordinate OpenTofu modules</td>
    </tr>
    <tr>
        <td><img width="32" src="https://github.com/velero-io.png"></td>
        <td><a href="https://velero.io">Velero</a></td>
        <td>Backs up and restores Kubernetes</td>
    </tr>
    <tr>
        <td><img width="32" src="https://zotregistry.dev/v2.0.2/assets/images/logo.svg"></td>
        <td><a href="https://zotregistry.dev">Zot Registry</a></td>
        <td>Private container registry</td>
    </tr>
</table>
