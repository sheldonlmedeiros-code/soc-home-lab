# Detection Rule: SSH Brute Force — Repeated Failed Logins

## 1. Rule Metadata
* **Rule Name:** `SSH brute force - repeated failed logins`
* **Rule Type:** Threshold (Kibana Security Detection Engine)
* **Severity:** Medium
* **Risk Score:** 47
* **Status:** Enabled
* **Author:** Sheldon Medeiros
* **MITRE ATT&CK:**
  * **Tactic:** Credential Access (`TA0006`)
  * **Technique:** Brute Force (`T1110`)
* **Related Investigation:** [Investigation 001: SSH Brute Force Detection](../investigations/001-ssh-brute-force.md)

---

## 2. Data Source & Requirements
* **Index Pattern:** `logs-system.auth-*`
* **Required Integration:** Elastic Agent **System** integration (`system.auth` dataset) collecting `/var/log/auth.log` on monitored Linux hosts (`linux-target`).
* **Required ECS Fields:**
  * `event.dataset`
  * `event.category`
  * `event.action`
  * `event.outcome`
  * `source.ip`
  * `user.name`
  * `host.name`

---

## 3. Detection Query & Logic

### Kibana Query Language (KQL)
```text
event.dataset : "system.auth" and event.category : "authentication" and event.action : "ssh_login" and event.outcome : "failure"