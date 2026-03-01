
# Automation Scripts (Python + Bash) — Incident Response Automation Toolkit

## Context

In real operations, speed matters—but so does proof.

When a service goes down, I don’t want to rely on memory, manual steps, or terminal scrollback. I want a repeatable response pattern that tells me **what failed, what evidence I captured, what I recovered, and how I proved the service was healthy again**.

This project shows how I automate the first part of incident response on Linux using **Bash and Python**. It focuses on the kind of work hiring teams expect from someone supporting production systems: **health validation, evidence capture, service recovery, backup execution, and verification**.

Instead of reacting manually during pressure, I built an automation toolkit that helps me move with discipline:

* confirm the failure fast
* capture evidence before changing anything
* recover the service safely
* verify the recovery worked
* create backup proof for operational continuity

---

## Problem

In real environments, incidents often start the same way:

* a user says the application is down
* the service is no longer responding
* logs are scattered
* recovery steps depend on who is on call
* there is no clean record of what happened

That creates real risk for operations teams:

* **slower mean time to recovery**
* **inconsistent troubleshooting**
* **missing evidence for postmortems**
* **manual recovery steps under pressure**
* **weak backup validation after an incident**

The problem is not just service failure. The bigger problem is when the response is **improvised, inconsistent, and hard to prove**.

---

## Solution

I built a lightweight **ops automation toolkit** using **Bash + Python** to standardize the most important early actions during an incident.

The toolkit automates:

* **Health checks** to validate service status, port availability, and endpoint response
* **Python-based endpoint validation** to confirm HTTP availability and response timing
* **Log capture** to collect system and service evidence into a reusable incident bundle
* **Service recovery** to restart failed services and record proof of success
* **Backup execution** to create timestamped archives of important data or configs
* **Backup verification** to confirm the latest backup exists and is usable

This project turns manual “figure it out live” recovery into a **repeatable operational workflow** with clear evidence at every stage.

---

## Architecture

![Architecture Diagram](./screenshots/architecture.png)

This project follows a simple but practical operational pattern:

**Linux host → Automation toolkit → Health checks / Log capture / Service recovery / Backup verification → Logs and incident evidence**

The automation layer acts like a small incident-response engine:

* it checks service health
* captures operational evidence
* performs recovery actions
* validates service restoration
* confirms backup integrity


---

## Workflow

### Goal 1 — Establish a healthy baseline before failure

Before simulating an incident, I confirm the service is running normally so I can clearly compare healthy vs failed behavior.

**What I’m proving:**

* the service is active
* the endpoint is reachable
* the environment is stable before failure simulation

**Screenshot:** `screenshots/00-baseline-healthy.png`
**Should show:** service healthy and endpoint responding successfully.

![Baseline Healthy](./screenshots/00-baseline-healthy.png)

---

### Goal 2 — Simulate a real outage

To test the automation properly, I simulate a production-style service outage.

**What I’m proving:**

* the service is no longer available
* the endpoint is unreachable
* the toolkit is being tested against a real failure state

**Screenshot:** `screenshots/01-service-down.png`
**Should show:** the service stopped or failed, with the endpoint no longer responding.

![Service Down](./screenshots/01-service-down.png)

---

### Goal 3 — Confirm the failure with automated health checks

Once the outage exists, I use automated validation to confirm the problem instead of relying on guesswork.

**What I’m proving:**

* the service is not active
* the expected port is not listening
* the HTTP check fails as expected

**Screenshot:** `screenshots/02-health-check-fail.png`
**Should show:** failed health-check results confirming the outage.

![Health Check Fail](./screenshots/02-health-check-fail.png)

---

### Goal 4 — Capture incident evidence before making changes

In real ops work, I capture logs first so I preserve evidence before recovery actions change the system state.

**What I’m proving:**

* incident evidence was collected immediately
* logs were packaged into a reusable bundle
* the environment is ready for troubleshooting or postmortem review

**Screenshot:** `screenshots/03-incident-bundle-created.png`
**Should show:** a generated incident bundle or archive for the failed service.

![Incident Bundle Created](./screenshots/03-incident-bundle-created.png)

---

### Goal 5 — Recover the service with a repeatable response action

After evidence collection, I run the recovery action to restore service quickly and consistently.

**What I’m proving:**

* the failed service can be brought back automatically
* the recovery action writes proof
* the system returns to a running state

**Screenshot:** `screenshots/04-recovery-success.png`
**Should show:** the service running again after recovery.

![Recovery Success](./screenshots/04-recovery-success.png)

---

### Goal 6 — Validate that users can reach the service again

Recovery is not complete until the endpoint is reachable again from a user perspective.

**What I’m proving:**

* the application responds after recovery
* service restoration is visible at the endpoint level
* recovery is validated, not assumed

**Screenshot:** `screenshots/05-endpoint-healthy.png`
**Should show:** successful endpoint response after recovery.

![Endpoint Healthy](./screenshots/05-endpoint-healthy.png)

---

### Goal 7 — Measure application health with Python-based verification

I also validate recovery using Python to confirm not just availability, but response quality and timing.

**What I’m proving:**

* the HTTP endpoint is healthy
* the application responds successfully
* response timing is captured as additional evidence

**Screenshot:** `screenshots/06-python-health-check.png`
**Should show:** successful Python health-check output with response status and timing.

![Python Health Check](./screenshots/06-python-health-check.png)

---

### Goal 8 — Run a post-incident backup

Once the service is stable again, I create a backup to protect critical configs or data after the incident.

**What I’m proving:**

* a fresh backup can be created on demand
* operational recovery includes continuity protection
* the backup process records proof of completion

**Screenshot:** `screenshots/07-backup-success.png`
**Should show:** successful backup creation after service recovery.

![Backup Success](./screenshots/07-backup-success.png)

---

### Goal 9 — Verify backup integrity

A backup is only useful if I can prove it exists and is not empty.

**What I’m proving:**

* the latest backup was detected successfully
* the backup file contains data
* backup verification is part of the operational workflow

**Screenshot:** `screenshots/08-backup-verify.png`
**Should show:** successful backup verification with valid file size/output.

![Backup Verify](./screenshots/08-backup-verify.png)

---

## Business Impact

This project demonstrates the kind of automation that reduces operational risk in real environments.

**Operational value:**

* **faster incident response** through repeatable automation
* **lower downtime** by reducing manual recovery delays
* **better evidence collection** for troubleshooting and postmortems
* **more consistent recovery execution** across incidents
* **stronger backup confidence** through automated verification

**Why this matters to a team:**

* it improves reliability without requiring heavyweight tooling
* it creates cleaner operational discipline during outages
* it makes incident handling easier to standardize across engineers
* it shows production thinking: **detect, preserve evidence, recover, verify**

---

## Troubleshooting

### Service recovery says success but the endpoint still fails

This usually means the process came back, but the application is still unhealthy.

Possible causes:

* invalid service configuration
* dependency failure
* application binding to the wrong port
* upstream startup issue

---

### Health check fails even though the service appears to be running

This usually points to a gap between **process state** and **real service availability**.

Possible causes:

* the service is active but not listening
* the wrong port is being checked
* the endpoint path is incorrect
* a firewall or local binding issue exists

---

### Incident bundle is incomplete

This usually means the expected logs were not available in the source location or the service logs are stored differently on that host.

Possible causes:

* journald is used instead of traditional log files
* retention is too short
* the service name does not match the log source
* permissions prevent full log collection

---

### Backup verification fails

This usually means the backup did not complete correctly or the output path was wrong.

Possible causes:

* archive creation failed
* destination path was invalid
* the newest file is empty
* the backup target was unavailable at runtime

---

### Service keeps failing after restart

This means the restart restored service temporarily but did not fix root cause.

Possible causes:

* bad configuration
* disk pressure
* out-of-memory conditions
* port conflicts
* application-level crash loops

This is exactly why I treat **restart as recovery**, not as the final solution.

---

## Useful CLI

### General operational checks

```bash
systemctl status nginx --no-pager
curl -I http://localhost
sudo ss -tulnp | grep -E '(:80\b|:443\b)'
```

### Service discovery and validation

```bash
systemctl list-units --type=service | grep -i nginx
sudo nginx -t
sudo systemctl restart nginx
```

### Log investigation

```bash
sudo journalctl -u nginx --since "30 min ago" --no-pager | tail -n 120
sudo journalctl -xe
sudo tail -n 200 /var/log/messages || true
```

### System health checks

```bash
df -h
free -m
top
ps aux --sort=-%mem | head -n 15
```

### Port conflict checks

```bash
sudo ss -ltnp | grep -E '(:80|:443)\b' || true
sudo lsof -i :80
sudo lsof -i :443
```

### Backup visibility

```bash
ls -lh backups/
tail -n 40 logs/backup.log
```

---

## Troubleshoot CLI

### Disk pressure investigation

```bash
df -h
df -i
sudo du -xh /var | sort -h | tail -n 30
```

### Log-based root cause investigation

```bash
sudo journalctl -u nginx --since "1 hour ago" --no-pager | tail -n 200
sudo tail -n 200 /var/log/nginx/error.log 2>/dev/null || true
```

### Configuration validation

```bash
sudo nginx -t
sudo systemctl reload nginx || sudo systemctl restart nginx
```

### OOM investigation

```bash
free -m
dmesg -T | egrep -i 'oom|killed process' | tail -n 50
sudo journalctl --since "1 hour ago" --no-pager | egrep -i 'oom|killed process|out of memory' | tail -n 100
systemctl show nginx -p NRestarts
```

### Immediate disk cleanup actions

```bash
sudo journalctl --vacuum-time=7d
sudo apt-get clean
sudo rm -rf /var/log/*.gz /var/log/*.[0-9] /var/log/*-???????? 2>/dev/null || true
sudo rm -rf /var/cache/apt/archives/*.deb 2>/dev/null || true
```

### Port conflict mitigation

```bash
sudo systemctl stop apache2 2>/dev/null || true
sudo systemctl stop httpd 2>/dev/null || true
```

---

## Cleanup

When testing is complete, I clean up generated operational artifacts so the environment stays organized.

Cleanup typically includes:

* removing temporary incident bundles
* clearing test backup archives if they are no longer needed
* rotating or removing test logs
* restoring the service to its intended final state
* unmasking or re-enabling any service changed during simulation

This keeps the project reusable for future incident drills and makes the environment ready for another clean test cycle.

