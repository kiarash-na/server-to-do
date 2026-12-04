---
id: 01-03
title: Automatic security updates
level: 1
risk: low
reversible: yes
downtime: none
time: ~10 min
os: any
---

# 03 — Automatic security updates

## 🐣 The simple version
New security holes are found every week. You will forget to patch. The server won't. This step makes security fixes install themselves overnight, so "did I patch that thing in the news?" is always answered with "already done".

## 💀 The techie version
**Goal:** security updates applied automatically on a schedule; reboots stay manual (or scheduled) — never mid-day surprises.

```bash
# Debian/Ubuntu — often already on (cloud images ship it); check first:
apt-config dump | grep -E 'Periodic::(Update-Package-Lists|Unattended-Upgrade) '   # both "1" = on
grep -A3 'Commandline: /usr/bin/unattended-upgrade$' /var/log/apt/history.log | tail   # real runs (dry runs are logged too, with --dry-run)
# Not on? Then:
sudo apt install unattended-upgrades -y
sudo dpkg-reconfigure -plow unattended-upgrades   # answer Yes
# Config: /etc/apt/apt.conf.d/50unattended-upgrades (security origins are on by default)

# RHEL/Fedora:
sudo dnf install dnf-automatic -y
# /etc/dnf/automatic.conf → apply_updates = yes
sudo systemctl enable --now dnf-automatic.timer

# Alpine: apk add apk-cron equivalents vary; a weekly `apk upgrade` cron is acceptable.
```

Worth knowing on Debian/Ubuntu:
- **Apt uses a mirror?** The stock origins still match if the mirror copies the distro's release data: `apt-cache policy | grep -- -security` should show `o=Ubuntu,a=<codename>-security` on Ubuntu.
- **Third-party repos (Docker etc.) are left out on purpose.** A `docker-ce` upgrade restarts every container (unless `live-restore` is on), so upgrade those by hand at a quiet time.
- **Kernel fixes install but wait for a reboot:** `/var/run/reboot-required` appears and the login banner says so. Reboot by hand at a quiet time, or schedule it with `Unattended-Upgrade::Automatic-Reboot "true"` + `Unattended-Upgrade::Automatic-Reboot-Time` in `50unattended-upgrades`.

## ✅ Verify it worked
```bash
systemctl is-active unattended-upgrades   # or dnf-automatic.timer → active
# Debian/Ubuntu dry run proving config parses:
sudo unattended-upgrade --dry-run --debug 2>&1 | tail -3
# The tail always says InstCount=0 in a dry run; what it would install right now:
sudo unattended-upgrade --dry-run --debug 2>&1 | grep -E 'Packages that will be upgraded|No packages found'
```

## 🚪 Human check
The service/timer is `active`. That's the whole gate — this step is low-risk.

## 🧯 If it went wrong
Nothing here can strand you. A bad auto-update is handled by the distro's package tools (`apt --fix-broken install`); the restore drill in Level 3 card 05 is the deeper safety net.
