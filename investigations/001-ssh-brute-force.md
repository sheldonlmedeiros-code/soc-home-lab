# Investigation 001: SSH Brute Force Detection

> Controlled lab test. Items marked **[VERIFY]** must be checked against your own Kibana results before publishing. Delete this note when done.

## 1. Alert Metadata

* **Rule Name:** SSH brute force - repeated failed logins
* **MITRE ATT&CK:** Credential Access, T1110 (Brute Force)
* **Severity:** Medium
* **Timestamp:** 2026-12-11 19:56:26 MST (UTC-7) / 2026-12-12 02:56:26 UTC
* **Source IP:** [REDACTED - lab admin workstation]
* **Target Host:** `linux-target` ([REDACTED - private IP])
* **Targeted Account:** `fakeuser` (invalid user)
* **Event Count:** 6 failed authentication attempts **[VERIFY: matches the count shown in the alert]**
* **Alert Status:** Closed, with a case created for the evidence **[VERIFY: closing reason chosen: ____]**

## 2. Detection Logic

The rule is a Kibana Security **Threshold** rule built on Elastic Common Schema (ECS) fields rather than raw message text.

* **Index pattern:** `logs-system.auth-*`
* **Query (KQL):**

```
event.dataset : "system.auth" and event.category : "authentication" and event.action : "ssh_login" and event.outcome : "failure"
```

* **Group by:** `source.ip`
* **Threshold:** >= 5 failed logins per source IP
* **Schedule:** runs every 5 minutes with a 1-minute additional look-back (about a 6-minute window)
* **Rule actions:** none; alerts are reviewed in Kibana Security > Alerts

Why this design: grouping by `source.ip` counts each source separately, and a threshold of 5 catches a burst of guesses while tolerating a typo or two.

## 3. Timeline and Triage

Using Kibana Security's **Investigate in timeline**, I reviewed the related `system.auth` events.

* **Authentication pattern:** 6 `ssh_login` events with `event.outcome: failure` from a single internal source IP, across two SSH connections (3 password prompts each).
* **Account validation:** the sshd messages read "Failed password for invalid user fakeuser", meaning the account does not exist on `linux-target`. This is repeated failed logins against one nonexistent account.
* **Compromise check:** queried successful logins (`event.outcome: success`) on `linux-target` for the source IP. **[VERIFY and edit: e.g. "The only successes were my own logins as my admin account; none for `fakeuser` or any other account during or after the alert window."]**
* **Other hosts:** **[VERIFY: only keep this line if you searched `logs-system.auth-*` for the same source IP on the other monitored host. Otherwise delete it.]**

## 4. Verdict

* **Classification:** Benign / expected (controlled lab simulation)
* **Reasoning:** the traffic came from my own administrative workstation as a deliberate test of the detection rule **[VERIFY: confirm the source IP is the computer you ran the test from]**. I documented the evidence in a case and closed the alert.

## 5. Response Playbook (if this had been malicious)

This is what I would do, not what I did here.

1. **Preserve evidence:** keep the alert and relevant logs before changing anything.
2. **Verify compromise:** check `system.auth` for `event.outcome: success` from the same `source.ip`, or for any valid account that was targeted.
3. **Contain the source:** block the address at the network edge or with a host firewall (`ufw` or `iptables`).
4. **Credential hygiene:** if a valid account was targeted or a login succeeded, reset the password, end active sessions and review `~/.ssh/authorized_keys` for persistence.
5. **Harden and escalate:** disable SSH password authentication in favor of keys, look for signs of post-exploitation, and escalate to incident response if found.

## 6. Limitations and Tuning

* **Limitations:** a slow attack spread over a long time can stay under the threshold, and an attacker who rotates source addresses is counted separately per address.
* **Likely false positives:** a user mistyping a password, or an automation script with stale credentials.
* **Tuning ideas:** exceptions for known admin hosts, severity that rises with attempt count, and a second rule for a **successful login after repeated failures**.

## 7. Evidence

Screenshots (addresses, hostnames and tokens hidden):

![Detection Rule Settings](../screenshots/rule-settings.png)
![Kibana SIEM Alert](../screenshots/alert.png)
![Kibana Discover View](../screenshots/discover.png)
![Kibana Discover Authentication Events](../screenshots/discover-events.png)

## 8. Lessons Learned

## 8. Lessons Learned

* **Validating ECS field names first:** Testing the query in Discover before creating the rule showed me that Elastic normalizes Linux SSH failures into structured fields (`event.action: "ssh_login"`, `event.outcome: "failure"`, and `source.ip`), which is much more reliable than matching raw log text.
* **Understanding rule schedule vs. look-back timing:** Setting the rule to run every 5 minutes with a 1-minute additional look-back creates an effective ~6-minute detection window, which matters when deciding how fast an alert fires versus how easily a slow brute-force attempt could slip past it.
* **Adding follow-up compromise detection:** Counting failed logins works well to confirm the pipeline end-to-end, but in a real environment I would pair this rule with a higher-priority alert for a successful login following multiple failures from the same `source.ip`, and replace `--insecure` agent enrollment with trusted TLS certificates.