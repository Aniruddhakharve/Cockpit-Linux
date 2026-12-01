# Cockpit on CentOS Stream 10 — Hands-On Lab Guide

## What is Cockpit?

**Cockpit** is a lightweight, web-based graphical interface for administering Linux servers. Developed and maintained by Red Hat, it runs on port `9090` over HTTPS and interacts directly with native Linux APIs (`systemd`, `journald`, `NetworkManager`, `firewalld`, and `PCP`) rather than maintaining a separate configuration database.

## Why Use Cockpit & What Problem Does It Solve?

Managing Linux servers exclusively over SSH works well for experienced engineers, but it creates friction in three common scenarios:

* **Faster Triage During Incidents:** Instead of running multiple `systemctl`, `journalctl`, `ss`, and `top` commands across separate terminal tabs, Cockpit surfaces service status, live logs, and resource spikes on a single screen.
* **Lower Barrier for Junior Admins:** New team members can safely inspect services, storage, networking, and logs visually while still having a full browser-based Bash terminal when CLI work is needed.
* **Zero Idle Resource Overhead:** Unlike heavy monitoring agents or legacy control panels, Cockpit uses **systemd socket activation**—it consumes virtually zero RAM (`~32 KB`) until an administrator actually opens the web UI.

---

## Lab Environment

| Component | Details |
| :--- | :--- |
| **Hostname** | `Alpha` |
| **Operating System** | CentOS Stream 10 (Coughlan) |
| **Kernel** | `Linux 6.12.0-277.el10.x86_64` |
| **Virtualization** | VMware Virtual Platform |
| **IP Address** | `192.168.93.131/24` (`ens33`) |
| **Cockpit Version** | `cockpit-372-1.el10` |

---

## Step-by-Step Lab Procedure

### Step 1: Pre-Flight System & Package Verification

Before installing any service, verify the OS version, network interface IP, and whether Cockpit packages are already present.

```bash
hostnamectl
ip -br a
rpm -qa | grep cockpit
```

**Observed Output:**
```text
 Static hostname: Alpha
Operating System: CentOS Stream 10 (Coughlan)
          Kernel: Linux 6.12.0-277.el10.x86_64
  Virtualization: vmware

lo               UNKNOWN        127.0.0.1/8 ::1/128 
ens33            UP             192.168.93.131/24 fe80::20c:29ff:fed0:b934/64
```
*(No `cockpit` packages were installed initially.)*

![System Pre-Flight Verification](../screenshots/01-system-preflight.png)

---

### Step 2: Install Cockpit

Install the `cockpit` meta-package, which pulls in the web server (`cockpit-ws`), backend command bridge (`cockpit-bridge`), core UI modules (`cockpit-system`, `cockpit-storaged`, `cockpit-packagekit`), and SELinux policies (`cockpit-ws-selinux`).

```bash
dnf install -y cockpit
rpm -qa | grep cockpit
```

**Observed Output:**
```text
cockpit-bridge-372-1.el10.noarch
cockpit-packagekit-372-1.el10.noarch
cockpit-system-372-1.el10.noarch
cockpit-storaged-372-1.el10.noarch
cockpit-ws-selinux-372-1.el10.x86_64
cockpit-ws-372-1.el10.x86_64
cockpit-372-1.el10.x86_64
```

![Cockpit Installation](../screenshots/02-cockpit-installation.png)

---

### Step 3: Enable and Start `cockpit.socket`

Enable **`cockpit.socket`** rather than `cockpit.service`. This leverages **systemd socket activation** so `systemd` (PID 1) listens on TCP port `9090` and spawns `cockpit-ws` on demand only when a browser connects.

```bash
systemctl enable --now cockpit.socket
systemctl status cockpit.socket --no-pager
ss -tulpn | grep 9090 | column -t
```

**Observed Output:**
```text
● cockpit.socket - Cockpit Web Service Socket
     Loaded: loaded (/usr/lib/systemd/system/cockpit.socket; enabled; preset: enabled)
     Active: active (listening) since Tue 2026-12-01 16:04:13 IST; 16s ago
     Listen: [::]:9090 (Stream)
      Tasks: 0 (limit: 11941)
     Memory: 32K (peak: 2.7M)

tcp  LISTEN  0  4096  *:9090  *:*  users:(("systemd",pid=1,fd=87))
```

![Cockpit Socket Status](../screenshots/03-cockpit-socket-status.png)

---

### Step 4: Configure `firewalld` for Cockpit

Allow the predefined `cockpit` service profile (`9090/tcp`) permanently through `firewalld` and reload the firewall configuration.

```bash
firewall-cmd --state
firewall-cmd --add-service=cockpit --permanent
firewall-cmd --reload
firewall-cmd --list-services
```

**Observed Output:**
```text
running
Warning: ALREADY_ENABLED: cockpit
success
success
cockpit dhcpv6-client http ssh
```

![Firewall Cockpit Rule](../screenshots/04-firewall-cockpit-rule.png)

---

### Step 5: Verify Root Restriction & Create a Dedicated Admin User

By default, Cockpit blocks direct `root` logins via `/etc/cockpit/disallowed-users` to enforce least-privilege access and proper audit trails. Instead of enabling `root` login, create a dedicated user in the `wheel` (sudo) group.

```bash
cat /etc/cockpit/disallowed-users
useradd -m -G wheel cockpitadmin
passwd cockpitadmin
id cockpitadmin
```

**Observed Output:**
```text
# List of users which are not allowed to login to Cockpit
root

uid=1001(cockpitadmin) gid=1001(cockpitadmin) groups=1001(cockpitadmin),10(wheel)
```

![Cockpit User Setup](../screenshots/05-cockpit-user-setup.png)

---

### Step 6: Access the Cockpit Web UI & Enable Administrative Access

1. Open a browser and navigate to `https://192.168.93.131:9090`.
2. Accept the self-signed TLS certificate warning (expected for internal lab servers).
3. Log in using `cockpitadmin` and the password configured in Step 5.
4. Click **Limited access** in the top navigation bar, select **Turn on administrative access**, and re-enter the `cockpitadmin` password.

**Verification:**
The top bar updates to **Administrative access**, and the **Overview** dashboard displays system health, hostname (`Alpha`), and live CPU/Memory metrics.

![Cockpit Dashboard with Administrative Access](../screenshots/06-cockpit-dashboard-admin.png)

---

### Step 7: Manage `systemd` Services & Inspect `journald` Logs

1. Click **Services** in the left navigation menu.
2. Search for `sshd` and select **`sshd.service`** (`OpenSSH server daemon`).
3. Inspect the unit status, boot toggle, memory usage (`2.95 MB`), and live **Service logs** pulled directly from `journald`.

![Cockpit Services sshd](../screenshots/07-cockpit-services-sshd.png)

---

### Step 8: Use the Web Terminal & Enable Historical Metrics (`pcp`)

By default, Cockpit only displays real-time resource graphs. To retain historical CPU, Memory, Disk I/O, and Network metrics, install **Performance Co-Pilot (`pcp`)** using Cockpit's built-in **Terminal**.

> **CentOS Stream 10 Note:** Starting in Cockpit 362+ (this lab runs Cockpit 372), the legacy `cockpit-pcp` package is obsoleted. Installing the base `pcp` package and enabling `pmcd` + `pmlogger` automatically unlocks historical metrics in Cockpit.

1. In the left sidebar under **Tools**, click **Terminal**.
2. Run the following commands inside the browser terminal:

```bash
sudo dnf install -y pcp
sudo systemctl enable --now pmcd pmlogger
sudo systemctl status pmlogger --no-pager
```

**Observed Output:**
```text
● pmlogger.service - PCP primary archive logger
     Loaded: loaded (/usr/lib/systemd/system/pmlogger.service; enabled; preset: enabled)
     Active: active (running) since Tue 2026-12-01 17:03:49 IST; 3s ago
   Main PID: 40364 (pmlogger)
     Memory: 2.8M (peak: 12.5M)
```

![Cockpit Terminal PCP Setup](../screenshots/08a-cockpit-terminal-pcp.png)

3. Navigate to **Overview** -> **View metrics and history** to verify that CPU, Memory, Disks, and Network historical graphs are actively recording.

![Cockpit Metrics and History](../screenshots/08b-cockpit-metrics-history.png)

---

## Troubleshooting & Real-World Notes

| Issue | Root Cause | Resolution |
| :--- | :--- | :--- |
| **`Permission denied` when logging in as `root`** | Cockpit explicitly blocks `root` in `/etc/cockpit/disallowed-users` by default. | Log in with a `wheel` group user (`cockpitadmin`) and click **Turn on administrative access**. |
| **`Error: Unable to find a match: cockpit-pcp`** | On CentOS Stream 10 (Cockpit 362+), `cockpit-pcp` was merged/obsoleted. | Install `pcp` (`sudo dnf install -y pcp`) and enable `pmcd` and `pmlogger`. |
| **Browser shows "Not Secure" / Certificate Warning** | Cockpit generates a self-signed TLS certificate in `/etc/cockpit/ws-certs.d/`. | Normal for internal labs; in production, replace with an internal CA or Let's Encrypt certificate. |
