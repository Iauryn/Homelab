Lauryn's Homelab | Project status: **BETA** 

# Security Operations Center, Threat Detection & Penetration Testing Environment

## Architecture Overview
This repository documents the design, deployment, and hardening of a self-hosted private cloud, Security Operations Center (SOC), and threat-hunting lab. Built on bare-metal virtualization with strict 802.1Q VLAN segmentation, the environment isolates hypervisor management planes, authenticated web applications, security monitoring pipelines, and internet-facing deception infrastructure.

## Hardware Specifications

- GL.iNet Flint 2 `MT-6000` Router:
    - 2.5G Ports: `2`
    - WiFi 6: `1,148 Mbps @ 2.4 GHz` and `4,804 Mbps @ 5 GHz`

- TP-Link `TL-SG108` Switch:
    - Ports: `8`
    - Speed: `1000Mbps`

- 2 × HP EliteDesk 800 G3:
    - CPU: `Intel Core i5-6500T @ 2.50GHz`
    - RAM: `32GB`
    - SSD: `500GB`

 ### Software stack

<table>
    <tr>
        <th>Logo</th>
        <th>Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><img width="32" src="https://media.printables.com/media/prints/543748/images/4374616_04ed4585-3662-4652-a84d-04621cb9f709/thumbs/inside/1280x960/png/proxmox.webp"></td>
        <td><a href="https://www.proxmox.com/en/">Proxmox</a></td>
        <td>Hypervisor Virtualization Environment</td>
    </tr>
</table>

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
    WAN <--> FW[OpenWrt Edge Firewall & Router]

    FW <-->|802.1Q VLAN Trunk| SW[Managed Layer-2 Switch]

    subgraph MGMT ["Management & Security Plane (Isolated VLAN)"]
        PVE[Proxmox VE Hypervisor]
        PBS[Proxmox Backup Server<br/>Incremental & Deduplicated Backups]
        WAZUH[Wazuh SIEM Manager<br/>Log Ingestion & FIM]
        GRAF[Grafana Monitoring Stack<br/>Metrics & Observability]
    end

    subgraph APPS ["Application & Identity Plane (Isolated VLAN)"]
        LXC[Docker Container Host]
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

    subgraph DMZ ["Deception & AppSec Sandbox (Isolated DMZ VLAN)"]
        TPOT[T-Pot Honeypot<br/>Threat Capture & Telemetry]
        JUICE[OWASP Juice Shop<br/>Web AppSec Testing]
    end

    SW --- MGMT
    SW --- APPS
    SW --- DMZ

    PVE -.->|Endpoint Telemetry| WAZUH
    LXC -.->|Endpoint Telemetry| WAZUH
    PVE <-->|Scheduled Backups| PBS
    GRAF -.->|Metrics Collection| PVE
    GRAF -.->|Metrics Collection| LXC
    HP -.->|Scoped API Telemetry| PVE

```

---

## Key Security Controls Implemented
* **Zero-Trust Identity & Portal Hardening:** Placed internal administrative web UIs behind Nginx reverse proxies integrated with Authelia to enforce Multi-Factor Authentication (TOTP/WebAuthn) and centralized session management.
* **Strict Honeypot Containment:** Isolated the T-Pot honeypot in a dedicated DMZ subnet with unidirectional WAN ingress and complete egress blocking toward internal management and application VLANs to prevent pivot attacks.
* **Micro-Segmentation:** Separated hypervisor management planes from application containers; inter-VLAN communication is denied by default and permitted only via explicit IP/port allowlists.
* **Full-Stack Visibility:** Combined host-level security event monitoring (Wazuh SIEM) with infrastructure performance telemetry (Grafana) and DNS query logging (AdGuard Home).
* **Automated Disaster Recovery:** Configured scheduled, deduplicated backups via Proxmox Backup Server to ensure rapid recovery from lab testing or configuration changes.
