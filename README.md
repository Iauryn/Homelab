# Enterprise Homelab, SOC & Threat Detection Environment

## Architecture Overview
This repository documents the design, deployment, and hardening of a self-hosted private cloud, Security Operations Center (SOC), and threat-hunting lab. Built on bare-metal virtualization with strict 802.1Q VLAN segmentation, the environment isolates hypervisor management planes, authenticated web applications, security monitoring pipelines, and internet-facing deception infrastructure.

### Core Infrastructure & Security Stack
* **Virtualization & Private Cloud (Proxmox VE):** Bare-metal Type-1 hypervisor hosting isolated Virtual Machines (VMs) and Linux Containers (LXCs) with VLAN-aware virtual bridges and resource isolation.
* **Network Segmentation & Firewalling (OpenWrt / GL.iNet Flint 2 & Managed Switching):** Enforces zero-trust inter-VLAN routing across dedicated subnets (`Management`, `Core Applications`, `DMZ / Deception`) over an 802.1Q trunk link, blocking lateral movement with default-deny firewall rules.
* **Reverse Proxy & Identity/Access Management (Nginx & Authelia):** Centralizes HTTPS ingress and TLS termination via Nginx reverse proxies, enforcing Single Sign-On (SSO) and Multi-Factor Authentication (MFA) via Authelia before granting access to internal web portals.
* **SIEM & Threat Detection (Wazuh SIEM):** Dedicated SIEM manager ingesting endpoint telemetry, authentication logs, and file integrity monitoring (FIM) data from infrastructure hosts via Wazuh agents.
* **Deception & Threat Intelligence (T-Pot Honeypot):** Isolated, multi-honeypot deception platform deployed in a strictly segmented DMZ/honeypot VLAN to capture, log, and analyze real-world reconnaissance, brute-force attempts, and exploit payloads.
* **Application Security Testing (OWASP Juice Shop):** Intentionally vulnerable web application deployed in an isolated container sandbox for practicing web exploitation, WAF rule tuning, and SIEM alert validation.
* **Observability & Metrics (Grafana Stack):** Time-series metrics collection and visualization dashboards tracking host performance, container resource utilization, and network throughput.
* **DNS Security & Container Operations (AdGuard Home, Docker, Dockge & Homepage):** Network-wide DNS sinkhole filtering malicious domains, paired with Docker Compose orchestration and an API-driven operational dashboard.
* **Disaster Recovery & Zero-Trust Access (Proxmox Backup Server & Tailscale):** Automated incremental, deduplicated backups via PBS and encrypted WireGuard mesh VPN access via Tailscale without exposing internal management ports.

---

## Infrastructure & Network Topology

```mermaid
flowchart TD
    WAN((Internet / WAN)) <-->|Encrypted WireGuard Mesh| TS[Tailscale Remote Access]
    WAN <--> FW[OpenWrt / Flint 2 Firewall & Router]

    FW <-->|802.1Q VLAN Trunk| SW[TP-Link Managed Switch]

    subgraph VLAN1 ["Management Plane (VLAN 1 - 10.10.10.0/24)"]
        PVE[Proxmox VE Hypervisor<br/>10.10.10.10]
        PBS[Proxmox Backup Server<br/>Incremental & Deduplicated Backups]
        WAZUH[Wazuh SIEM Manager VM<br/>10.10.10.81]
        GRAF[Grafana Monitoring Stack<br/>Metrics & Observability]
    end

    subgraph VLAN20 ["Application & Identity Plane (VLAN 20 - 10.10.20.0/24)"]
        LXC[Docker LXC Host<br/>10.10.20.50]
        NGINX[Nginx Reverse Proxy<br/>TLS Termination]
        AUTH[Authelia<br/>SSO & MFA Provider]
        AGH[AdGuard Home<br/>Network DNS Sinkhole]
        DOCKGE[Dockge<br/>Compose Orchestrator]
        HP[Homepage<br/>Ops Dashboard]
        
        NGINX <-->|Auth Verification| AUTH
        NGINX --> HP
        NGINX --> DOCKGE
        NGINX --> GRAF
        LXC --- AGH
    end

    subgraph DMZ ["Isolated Deception & AppSec Lab (DMZ VLAN)"]
        TPOT[T-Pot Honeypot VM<br/>Threat Capture & Telemetry]
        JUICE[OWASP Juice Shop<br/>Web AppSec Sandbox]
    end

    SW --- VLAN1
    SW --- VLAN20
    SW --- DMZ

    PVE -.->|Wazuh Agent Logs| WAZUH
    LXC -.->|Wazuh Agent Logs| WAZUH
    PVE <-->|Scheduled Backups| PBS
    GRAF -.->|Scrapes Metrics| PVE
    GRAF -.->|Scrapes Metrics| LXC
    HP -.->|API Telemetry<br/>Firewall Permitted| PVE
```

---

## Key Security Controls Implemented
* **Zero-Trust Identity & Portal Hardening:** Placed internal administrative web UIs behind Nginx reverse proxies integrated with Authelia to enforce Multi-Factor Authentication (TOTP/WebAuthn) and centralized session management.
* **Strict Honeypot Containment:** Isolated the T-Pot honeypot in a dedicated DMZ subnet with unidirectional WAN ingress and complete egress blocking toward internal management and application VLANs to prevent pivot attacks.
* **Micro-Segmentation:** Separated hypervisor management planes from application containers; inter-VLAN communication is denied by default and permitted only via explicit IP/port allowlists.
* **Full-Stack Visibility:** Combined host-level security event monitoring (Wazuh SIEM) with infrastructure performance telemetry (Grafana) and DNS query logging (AdGuard Home).
* **Automated Disaster Recovery:** Configured scheduled, deduplicated backups via Proxmox Backup Server to ensure rapid recovery from lab testing or configuration changes.
