# SOC Home Lab

A small home lab for practicing security monitoring: log collection, detection engineering and investigation write-ups.

## Architecture

* **Host:** a small desktop server running Proxmox VE (8GB RAM, internal SSD, external SSD for backups)
* **`elastic-siem` VM:** Ubuntu 24.04 running Elasticsearch, Kibana and Fleet Server (Elastic 9.x)
* **`linux-target` VM:** Ubuntu 24.04 with a Fleet-managed Elastic Agent collecting authentication logs
* **Remote administration:** Tailscale to reach the Proxmox host
* **Backups:** Proxmox `vzdump` to external storage (restore not yet tested)

## Lab Architecture
![SOC Home Lab Architecture](architecture/diagram.jpeg)

## Detections

| ID | Detection | ATT&CK | Status |
|----|-----------|--------|--------|
| 001 | SSH brute force: repeated failed logins | T1110 | Tested with a controlled simulation |

## Investigations

* [001: SSH Brute Force Detection](investigations/001-ssh-brute-force.md)

## What I learned and what is next

* Fixed several real problems along the way: a stopped Proxmox status service, an architecture mismatch (ARM vs x86_64 agent), a file-permission problem that stopped Elasticsearch after a reboot, and exposed secrets that I revoked and replaced.
* Next: a rule for a successful login after repeated failures, a Windows endpoint with Sysmon once I add more RAM, and a tested backup restore.

## Known limitations

* Fleet Server uses a self-signed certificate, so the lab agent enrolls with certificate verification skipped. That is acceptable for a home lab, not for production.
* The lab has 8GB of RAM, so I run only the VMs I need at a time.
* The free Elastic tier limits some alert notification options, so alerts are reviewed in Kibana.

## Safety

All testing is done only against machines I own. No real addresses, credentials, tokens, keys or backups are published here.

## Repo layout

```
soc-home-lab/
├── README.md
├── architecture/
├── detections/
├── investigations/
│   └── 001-ssh-brute-force.md
└── screenshots/
```
