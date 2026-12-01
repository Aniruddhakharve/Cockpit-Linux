<div align="center">

# Cockpit-Linux

### Hardened Web-Based Linux Server Administration on CentOS Stream 10

A hands-on Linux system administration lab deploying Red Hat **Cockpit (`cockpit-372`)** with `systemd` socket activation, least-privilege `wheel` elevation, `firewalld` service profiling, and **Performance Co-Pilot (`pcp`)** historical telemetry.

[![Status](https://img.shields.io/badge/Status-Verified%20Lab-brightgreen?style=for-the-badge)](docs/cockpit-lab-guide.md)
[![Version](https://img.shields.io/badge/Version-v1.0.0-informational?style=for-the-badge)](docs/cockpit-lab-guide.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)
[![Demo](https://img.shields.io/badge/Demo-Screenshots-blue?style=for-the-badge)](#screenshots--demonstration)

![OS](https://img.shields.io/badge/OS-CentOS%20Stream%2010-262577?style=flat-square&logo=centos&logoColor=white)
![Cockpit](https://img.shields.io/badge/Cockpit-v372--1.el10-EE0000?style=flat-square&logo=redhat&logoColor=white)

**Install. Configure. Secure. Verify.**

<br />

<img src="screenshots/06-cockpit-dashboard-admin.png" alt="Cockpit Dashboard on CentOS Stream 10 with Administrative Access Enabled" width="85%" />

<br />

[Overview](#overview) • [Tech Stack](#tech-stack) • [Architecture](#architecture) • [Implementation](#implementation) • [Screenshots](#screenshots--demonstration) • [Troubleshooting](#troubleshooting) • [Roadmap](#roadmap)

</div>

---

## Overview

Managing Linux servers exclusively over SSH slows down incident triage when engineers need to correlate `systemd` unit health, `journald` logs, and historical CPU/RAM/Disk spikes simultaneously. This lab builds and verifies a production-aligned **Cockpit** deployment on **CentOS Stream 10** (`Alpha`, Kernel `6.12.0-277.el10.x86_64`) using native Linux security boundaries rather than disabling controls to make the lab pass.

### What I Built

* **Zero-Idle-Overhead Socket Activation:** Enabled `cockpit.socket` instead of an always-on daemon so `systemd` (PID 1) holds TCP port `9090` at **32 KB idle RAM** and spawns `cockpit-ws` strictly on demand.
* **Least-Privilege Web Administration:** Preserved `/etc/cockpit/disallowed-users` blocking direct `root` login and provisioned a dedicated `wheel` group account (`cockpitadmin`, `uid=1001`) using on-demand **Administrative access** elevation.
* **Host Firewall & SELinux Alignment:** Allowed traffic exclusively through the persistent `firewalld` `cockpit` service profile (`9090/tcp`) while retaining `cockpit-ws-selinux` policies in enforcing mode.
* **CentOS Stream 10 Historical Telemetry Fix:** Resolved the obsoleted `cockpit-pcp` package error on Cockpit 372 by deploying base `pcp` (`pmcd` + `pmlogger`) directly from the Cockpit Web Terminal, unlocking persistent CPU, Memory, Disk, and Network history graphs.
* **End-to-End Verification & Runbook:** Captured terminal and browser proof across all 8 lab stages in [`docs/cockpit-lab-guide.md`](docs/cockpit-lab-guide.md) so any junior Linux administrator can reproduce the deployment cleanly.

---

## Tech Stack

<div align="center">

[![Tech Stack](https://skillicons.dev/icons?i=linux,redhat,bash,git,github)](https://skillicons.dev)

</div>

| Component / Daemon | Version / Package | Architectural Role |
| :--- | :--- | :--- |
| **CentOS Stream 10** | Kernel `6.12.0-277.el10.x86_64` | Base RHEL-family Linux server (`Alpha`, `192.168.93.131/24`) |
| **Cockpit Web Console** | `cockpit-372-1.el10` | Lightweight HTTPS (`:9090`) management UI (`cockpit-ws`, `cockpit-bridge`, `cockpit-system`) |
| **systemd (`cockpit.socket`)** | Native PID 1 | Socket-activated listener on `*:9090` with ~32 KB idle footprint |
| **firewalld** | `cockpit` service profile | Host-based firewall persistently permitting `9090/tcp`, `ssh`, and `http` |
| **SELinux & PAM** | `cockpit-ws-selinux` + `disallowed-users` | Enforces mandatory access controls, blocks `root` login, and audits `wheel` elevation |
| **Performance Co-Pilot (`pcp`)** | `pmcd` + `pmlogger` | Collects and archives historical CPU, RAM, Disk I/O, and Network telemetry |
| **journald & Web Terminal** | Native Linux subsystems | Live service log inspection (`sshd.service`) and browser-based Bash administration |

---

## Architecture

### 1. End-to-End Request & Socket Activation Flow

Traffic hits TCP port `9090` over HTTPS, passes `firewalld`, and wakes `cockpit-ws` and `cockpit-bridge` via `systemd` socket activation. Cockpit talks directly to native Linux APIs (`systemd`, `journald`, `NetworkManager`) and `pcp` with no intermediate configuration database.

<div align="center">
  <img src="assets/diagrams/cockpit-architecture.svg" alt="Cockpit End-to-End Architecture on CentOS Stream 10" width="100%" />
</div>

<details>
<summary>View Mermaid Source Diagram</summary>

```mermaid
flowchart LR
    B[Admin Browser<br/>HTTPS :9090] --> FW[firewalld<br/>service: cockpit]
    FW --> SOCK[systemd PID 1<br/>cockpit.socket • 32K idle]
    SOCK --> WS[cockpit-ws & cockpit-bridge<br/>SELinux Enforcing]
    WS --> API[Native Linux APIs<br/>systemd • journald • Terminal]
    WS --> PCP[PCP Telemetry<br/>pmcd + pmlogger • 2.8M]
```

</details>

### 2. Authentication & Least-Privilege Elevation Flow

Direct `root` logins are rejected at PAM via `/etc/cockpit/disallowed-users`. Administrators authenticate as `cockpitadmin` (`wheel`), start in **Limited access**, and elevate via Polkit/`sudo` only when performing privileged changes.

<div align="center">
  <img src="assets/diagrams/cockpit-auth-security-flow.svg" alt="Cockpit Authentication and Least-Privilege Access Flow" width="100%" />
</div>

<details>
<summary>View Mermaid Source Diagram</summary>

```mermaid
flowchart LR
    R[Login as root] --> D[/etc/cockpit/disallowed-users/]
    D --> X[Permission Denied]
    U[cockpitadmin • wheel] --> L[Limited Access Session]
    L --> P[Polkit / sudo Password Re-entry]
    P --> A[Administrative Access]
```

</details>

### 3. CentOS Stream 10 PCP Historical Telemetry Pipeline

Starting in Cockpit 362+, the legacy `cockpit-pcp` package is obsoleted. Installing base `pcp` and enabling `pmcd` + `pmlogger` writes performance archives under `/var/log/pcp/pmlogger/Alpha/`, which Cockpit 372 reads natively.

<div align="center">
  <img src="assets/diagrams/cockpit-pcp-telemetry-flow.svg" alt="PCP Historical Telemetry Pipeline on CentOS Stream 10" width="100%" />
</div>

<details>
<summary>View Mermaid Source Diagram</summary>

```mermaid
flowchart LR
    K[Linux Kernel 6.12<br/>CPU • RAM • Disk • ens33] --> PMCD[pmcd.service<br/>Collector Daemon]
    PMCD --> LOG[pmlogger.service<br/>Archive Writer • 2.8M]
    LOG --> UI[Cockpit 372<br/>Metrics & History UI]
```

</details>

---

## Repository Structure

```text
Cockpit-Linux/
├── README.md                                      # Portfolio overview, architecture, walkthrough & evidence
├── LICENSE                                        # Repository license
├── .gitignore                                     # Ignore OS and editor
├── assets/
│   └── diagrams/
│       ├── cockpit-architecture.svg               # Animated end-to-end architecture diagram
│       ├── cockpit-auth-security-flow.svg         # Animated auth & least-privilege elevation diagram
│       └── cockpit-pcp-telemetry-flow.svg         # Animated PCP historical telemetry pipeline
├── docs/
│   └── cockpit-lab-guide.md                       # Complete 8-step reproducible lab guide
└── screenshots/
    ├── 01-system-preflight.png                    # Baseline OS, IP, and package verification
    ├── 02-cockpit-installation.png                # Cockpit 372 meta-package installation
    ├── 03-cockpit-socket-status.png               # systemd socket activation & ss -tulpn proof
    ├── 04-firewall-cockpit-rule.png               # firewalld cockpit service verification
    ├── 05-cockpit-user-setup.png                  # disallowed-users check & wheel user creation
    ├── 06-cockpit-dashboard-admin.png             # Overview UI with Administrative access active
    ├── 07-cockpit-services-sshd.png               # sshd.service status & live journald logs
    ├── 08a-cockpit-terminal-pcp.png               # Web Terminal pmlogger activation
    └── 08b-cockpit-metrics-history.png            # Historical CPU, RAM, Disk & Network graphs
```

---

## Implementation

For full explanations of every command and output, see the complete step-by-step runbook in [`docs/cockpit-lab-guide.md`](docs/cockpit-lab-guide.md).

<details>
<summary><b>Environment Variables & Configuration Parameters</b></summary>

> **Security Reminder:** Never commit real passwords, private TLS keys, or production server credentials to version control.

| Parameter | Lab Value | Purpose |
| :--- | :--- | :--- |
| `HOSTNAME` | `Alpha` | Target CentOS Stream 10 VMware host |
| `SERVER_IP` | `192.168.93.131/24` | Management IP on interface `ens33` |
| `COCKPIT_PORT` | `9090/tcp` | Default HTTPS socket-activated port |
| `ADMIN_USER` | `cockpitadmin` | Dedicated `wheel` group user (`uid=1001`) |
| `DISALLOWED_USERS_FILE` | `/etc/cockpit/disallowed-users` | Blocks direct `root` web login |
| `TLS_CERT_DIR` | `/etc/cockpit/ws-certs.d/` | Auto-generated self-signed lab TLS certificate directory |
| `PCP_ARCHIVE_DIR` | `/var/log/pcp/pmlogger/Alpha/` | Persistent metric archives read by Cockpit 372 |

</details>

### 1. Install Cockpit & Enable Socket Activation

```bash
sudo dnf install -y cockpit
sudo systemctl enable --now cockpit.socket
```

### 2. Allow Cockpit Through `firewalld`

```bash
sudo firewall-cmd --add-service=cockpit --permanent
sudo firewall-cmd --reload
```

### 3. Provision Least-Privilege Admin User

```bash
cat /etc/cockpit/disallowed-users
sudo useradd -m -G wheel cockpitadmin
sudo passwd cockpitadmin
```

### 4. Enable Historical Telemetry via PCP (CentOS Stream 10)

```bash
sudo dnf install -y pcp
sudo systemctl enable --now pmcd pmlogger
```

### 5. Post-Deployment Verification Checks

```bash
systemctl status cockpit.socket pmlogger --no-pager
ss -tulpn | grep 9090 | column -t
firewall-cmd --list-services
id cockpitadmin
```

**Observed Output (`Alpha`):**

```text
● cockpit.socket - active (listening) | Memory: 32K (peak: 2.7M)
tcp  LISTEN  0  4096  *:9090  *:*  users:(("systemd",pid=1,fd=87))
cockpit dhcpv6-client http ssh
uid=1001(cockpitadmin) gid=1001(cockpitadmin) groups=1001(cockpitadmin),10(wheel)
● pmlogger.service - active (running) | Memory: 2.8M (peak: 12.5M)
```

---

## Skills Demonstrated

* **Linux Systems & Service Lifecycle:** Managing `systemd` socket activation (`cockpit.socket`), inspecting TCP listeners (`ss -tulpn`), and triaging running daemons (`sshd.service`, `pmcd`, `pmlogger`).
* **Security & Access Control:** Enforcing least-privilege web administration (`/etc/cockpit/disallowed-users`, `wheel` group Polkit elevation), preserving SELinux (`cockpit-ws-selinux`), and scoping host firewall rules (`firewalld`).
* **Observability & Incident Triage:** Filtering `journald` unit logs and configuring Performance Co-Pilot (`pcp`) archives for historical CPU, Memory, Disk I/O, and Network analysis.
* **Technical Documentation:** Authoring reproducible Linux runbooks, architecture diagrams, and verified command outputs for team onboarding.

---

## Screenshots & Demonstration

| Stage | Verification Proof |
| :--- | :--- |
| **1. Pre-Flight Baseline** | ![System Pre-Flight](screenshots/01-system-preflight.png) |
| **2. Cockpit Installation** | ![Cockpit Installation](screenshots/02-cockpit-installation.png) |
| **3. Socket Activation (`32K` idle)** | ![Cockpit Socket Status](screenshots/03-cockpit-socket-status.png) |
| **4. Firewall Rule (`cockpit`)** | ![Firewall Cockpit Rule](screenshots/04-firewall-cockpit-rule.png) |
| **5. Least-Privilege User Setup** | ![Cockpit User Setup](screenshots/05-cockpit-user-setup.png) |
| **6. Admin Dashboard Access** | ![Cockpit Dashboard Admin](screenshots/06-cockpit-dashboard-admin.png) |
| **7. Service & Log Triage (`sshd`)** | ![Cockpit Services sshd](screenshots/07-cockpit-services-sshd.png) |
| **8a. Web Terminal PCP Setup** | ![Cockpit Terminal PCP](screenshots/08a-cockpit-terminal-pcp.png) |
| **8b. Historical Metrics & Graphs** | ![Cockpit Metrics History](screenshots/08b-cockpit-metrics-history.png) |

---

## Troubleshooting

Full troubleshooting details are documented in [`docs/cockpit-lab-guide.md#troubleshooting--real-world-notes`](docs/cockpit-lab-guide.md#troubleshooting--real-world-notes).

| Symptom | Root Cause | Verified Resolution |
| :--- | :--- | :--- |
| `Permission denied` on `root` login | `root` is explicitly blocked in `/etc/cockpit/disallowed-users` by default | Sign in with a `wheel` user (`cockpitadmin`) and click **Turn on administrative access** |
| `Unable to find a match: cockpit-pcp` | Cockpit 362+ on CentOS Stream 10 obsoleted the separate `cockpit-pcp` package | Install base `pcp` (`sudo dnf install -y pcp`) and enable `pmcd` and `pmlogger` |
| Browser warns `Not Secure` on `:9090` | Cockpit auto-generates a self-signed TLS certificate in `/etc/cockpit/ws-certs.d/` | Expected for internal labs; replace with an internal CA or Let's Encrypt cert in production |

---

## Security & Operational Considerations

* **TLS Certificates:** This lab uses Cockpit's auto-generated self-signed certificate (`/etc/cockpit/ws-certs.d/`). In production, deploy a CA-signed certificate (`.cert` + `.key`) and verify with `remotectl certificate`.
* **Network Exposure:** Restrict `9090/tcp` to a dedicated management VLAN, VPN, or bastion subnet rather than exposing Cockpit to public networks.
* **Auditability:** Keeping `root` in `/etc/cockpit/disallowed-users` ensures every elevated action is logged against a named `wheel` user in `journald`.
* **Resource Cleanup (Lab Environment):** This lab runs locally on VMware Workstation with zero cloud billing cost. To remove Cockpit cleanly: `sudo systemctl disable --now cockpit.socket pmlogger pmcd && sudo firewall-cmd --remove-service=cockpit --permanent && sudo firewall-cmd --reload`.

---

## Key Learnings

* **Socket activation is a major operational win:** `systemd` holds port `9090` at `32 KB` RAM with zero idle web processes until an admin connects.
* **Distribution versions matter in real troubleshooting:** Testing on CentOS Stream 10 surfaced the `cockpit-pcp` deprecation immediately, demonstrating why checking native package changes beats blindly following older RHEL 8/9 tutorials.
* **Never disable security controls to bypass an error:** Solving the initial `root` `Permission denied` error with a `wheel` account kept least-privilege and auditability intact.

---

## Roadmap

- [x] Clean installation and verification of Cockpit 372 on CentOS Stream 10
- [x] `systemd` socket activation and `firewalld` service profiling
- [x] Least-privilege `wheel` user setup with Administrative access elevation
- [x] Historical performance metrics via Performance Co-Pilot (`pcp`)
- [ ] Replace self-signed TLS certificate with an internal CA certificate in `/etc/cockpit/ws-certs.d/`
- [ ] Configure multi-host management (`cockpit-machines` / SSH bastion host switching)
- [ ] Restrict `cockpit` firewall access to a dedicated management CIDR using `firewalld` rich rules