# SOC Home Lab Architecture Overview

## 1. Environment Summary
This home lab is a self-hosted Security Operations Center (SOC) and detection-engineering environment built on **Proxmox VE**. It simulates enterprise endpoint telemetry collection, centralized log ingestion, custom SIEM detection rules, and Tier 1 alert triage across virtualized Linux infrastructure.

* **Hypervisor:** Proxmox VE (`ivan`)
* **SIEM & Log Management:** Elastic Stack (Elasticsearch, Kibana, Fleet Server)
* **Endpoint Telemetry:** Elastic Agent (`system` / `system.auth` integration)
* **Remote Access & Management:** Tailscale mesh VPN and SSH local port forwarding

---

## 2. Core Infrastructure & Roles

| Component | Platform / OS | Role & Responsibilities |
| :--- | :--- | :--- |
| **Hypervisor (`ivan`)** | Proxmox VE (Bare-metal) | Hosts virtual machines, isolates lab compute resources, and manages virtual networking (`vmbr0`). |
| **Elastic SIEM / Fleet Server** | Linux VM (Ubuntu Server) | Runs Elasticsearch (storage/indexing), Kibana (SIEM UI, Timeline, Cases, Detection Engine), and Fleet Server (agent enrollment and policy management). |
| **Monitored Endpoint (`linux-target`)** | Linux VM (Ubuntu Server) | Target server monitored by Elastic Agent; forwards authentication (`system.auth`) and system telemetry to Fleet/Elasticsearch. |
| **Admin / Simulation Workstation** | Windows / macOS Workstation | Used for lab administration, Kibana triage via SSH tunnel, GitHub documentation, and controlled adversary emulation (e.g., SSH brute-force testing). |

---

## 3. Telemetry & Access Data Flow

1. **Telemetry Generation (`linux-target`):** Authentication events (such as SSH login attempts recorded in `/var/log/auth.log`) are captured in real time by the installed **Elastic Agent**.
2. **Ingestion & Normalization:** Elastic Agent ships logs over HTTPS to **Fleet Server / Elasticsearch**, parsing raw events into **Elastic Common Schema (ECS)** fields (e.g., `event.dataset: "system.auth"`, `event.action: "ssh_login"`, `source.ip`, `event.outcome`) under `logs-system.auth-*`.
3. **Detection & Alerting:** The **Kibana Detection Engine** evaluates scheduled threshold rules against ingested ECS data and generates alerts in the Kibana Security queue when conditions match.
4. **Administrative Access:** Kibana (`port 5601`) is not exposed to the public internet. Administrative access is restricted to the local lab network and **Tailscale**, using SSH local port forwarding (`ssh -L 5601:localhost:5601`) to access the web interface over an encrypted tunnel.

*(Optional: Add a redacted topology diagram here once created, e.g., `![Lab Topology](../screenshots/lab-topology.png)`)*

---

## 4. Security Boundaries & Lab Trade-Offs
* **Authorized Scope Only:** All adversary simulations and detection tests are executed exclusively against virtual machines owned and operated within this isolated home lab. No real private IP addresses, MAC addresses, host credentials, or enrollment tokens are published in this repository.
* **Self-Signed TLS Certificate (`--insecure`):** Because the lab uses Elastic's quick-start self-signed TLS certificate rather than an internal Public Key Infrastructure (PKI), Elastic Agent on `linux-target` was enrolled using the `--insecure` flag. In a production environment, an internal Certificate Authority (CA) would be deployed so agents validate TLS trust natively.
* **Single-Node Resource Footprint:** Elasticsearch and Kibana run on a single lab VM rather than a multi-node cluster to fit home-server hardware constraints while preserving full SIEM detection and investigation functionality.