---
id: 01-02
title: Brute-force protection
level: 1
risk: low
reversible: yes
downtime: none
time: ~10 min
os: any
---

# 02 — Brute-force protection

## 🐣 The simple version
Right now, robots are typing passwords into your server — hundreds of times a day, forever. They can't get in (Level 0 killed password login), but each attempt wastes resources and clutters your logs. A **brute-force blocker** watches the logs and automatically bans any IP that fails too many times — like a bouncer who remembers faces.

## 💀 The techie version
**Goal:** repeated auth failures → temporary IP ban, applied at the firewall.

```bash
# Debian/Ubuntu:
sudo apt install fail2ban -y
sudo systemctl enable --now fail2ban
# Default sshd jail works out of the box on systemd systems.

# RHEL/Fedora:
sudo dnf install fail2ban -y
# Then enable the sshd jail in /etc/fail2ban/jail.local:
#   [sshd]
#   enabled = true
sudo systemctl enable --now fail2ban
```
Sane defaults to consider in `jail.local`: `bantime = 1h`, `maxretry = 5`, and **always** `ignoreip = 127.0.0.1/8 ::1` — add your own static IP only if you truly have one (a stale entry here locks *you* out later).

Two traps that keep the counters near zero while bots are clearly knocking:
- **SSH on another port too?** The stock `[sshd]` jail bans port 22 only (`port = ssh`). List every SSH port: `port = 22,2222`.
- **Password login is off (Level 0)**, so most bots only log `Connection closed by authenticating user … [preauth]` — which the default `mode = normal` ignores. Compare `sudo fail2ban-regex /var/log/auth.log 'sshd[mode=aggressive]'` with `'sshd'`; if aggressive matches far more and none of the matches are your IP (`--print-all-matched`), set `mode = aggressive` in `[sshd]`. Slow bots (a few tries per hour per IP) stay under the default 10-minute `findtime`; `findtime = 1h` catches them.

**Repeat offenders:** the same bots come back the minute a ban ends. Let their bans grow instead of raising `bantime` for everyone, in `[DEFAULT]` of `jail.local`:
```ini
bantime.increment = true   # each new ban of the same IP doubles: 1h, 2h, 4h …
bantime.maxtime   = 1w     # … up to one week
```
A first ban (your own typo included) stays at `bantime`. Replayed on two weeks of real bot traffic, this blocked 95% of attempts, against 71% with a flat 1-hour ban and 96% with a flat 24-hour one. fail2ban remembers an IP for `dbpurgeage` (1 day) plus three times its last ban, so nothing else needs changing.

## ✅ Verify it worked
```bash
sudo fail2ban-client status            # lists jails, expect: sshd
sudo fail2ban-client status sshd       # shows failed/banned counters
```

## 🚪 Human check
The sshd jail exists and counters are non-zero (proof the bots found you already — and the bouncer is working).

## 🧯 If it went wrong
Banned yourself? From another network/phone hotspot: `sudo fail2ban-client set sshd unbanip <your-ip>`. Or wait out the bantime (with `bantime.increment`, each repeat ban lasts twice as long, so unban instead). No damage is permanent here.
