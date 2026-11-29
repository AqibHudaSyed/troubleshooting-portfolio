# Coverage Tracker

What I have practiced so far. Updated after every case.

✅ done · 🟡 started · ⬜ not yet

## Topics

Goal: 50 cases, about 1 hour a day.

- **Phase 1** (until about 20 Dec): 21 cases, so every topic is covered at least once.
- **Phase 2** (after that): the remaining cases, marked "Phase 2" below, to go deeper into each topic.

| # | Topic | Case 1 | Case 2 | Case 3 | Case 4 |
|---|---|---|---|---|---|
| 01 | Linux system and auth logs | ✅ | ✅ | ⬜ | Phase 2 |
| 02 | Network and tcpdump | ✅ | ✅ | ⬜ | Phase 2 |
| 03 | DNS | ⬜ | ⬜ | Phase 2 | Phase 2 |
| 04 | Web servers and HTTP | ⬜ | ⬜ | Phase 2 | Phase 2 |
| 05 | Disk, CPU, memory, processes | ⬜ | ⬜ | Phase 2 | Phase 2 |
| 06 | Services, cron, app and DB logs | ⬜ | ⬜ | Phase 2 | Phase 2 |
| 07 | Firewall and SSL/TLS | ⬜ | ⬜ | Phase 2 | Phase 2 |
| 08 | Windows and Active Directory | ⬜ | Phase 2 | Phase 2 | Phase 2 |
| 09 | IT support basics (DHCP, VPN, email) | ⬜ | Phase 2 | Phase 2 | Phase 2 |
| 10 | AWS cloud | ⬜ | Phase 2 | Phase 2 | Phase 2 |
| 11 | Security alerts (SIEM) | ⬜ | Phase 2 | Phase 2 | Phase 2 |
| 12 | Multi-source incidents | ⬜ | Phase 2 | Phase 2 | Phase 2 |

## Logs

| Log | Status | Practiced in |
|---|---|---|
| `auth.log` / `secure` | ✅ | Linux 1, Linux 2, grep drills 1 and 2 |
| tcpdump output | ✅ | Network 1, Network 2, flags drill |
| `syslog` / `messages` / `journalctl` | ⬜ | |
| Nginx `access.log` / `error.log` | ⬜ | |
| `kern.log` / `dmesg` | ⬜ | |
| Firewall (ufw, iptables) | ⬜ | |
| App and database logs | ⬜ | |
| Cron, `dpkg` / `dnf` | ⬜ | |
| DNS tools (`dig`, `nslookup`) | ⬜ | |
| Windows Event Logs | ⬜ | |
| AWS (CloudTrail, VPC Flow Logs) | ⬜ | |
| SIEM alerts | ⬜ | |

## Commands

| Command | Status |
|---|---|
| `grep`, `grep -c`, `grep -v`, `grep -i` | ✅ |
| `grep -A` / `-B`, time window (`03:2[0-9]`) | ✅ |
| `head -1`, `tail -1` | ✅ |
| `wc -l` | ✅ |
| `awk '{print $N}'`, `$(NF-N)` | ✅ |
| `sort \| uniq -c \| sort -rn` | ✅ |
| `ss -tlnp`, `curl` | 🟡 read only |
| `tail -f`, `less` | ⬜ |
| `journalctl` | ⬜ |
| `dig`, `nslookup` | ⬜ |
| `df`, `du`, `free`, `top` | ⬜ |
| `uptime` + `nproc` (load), `vmstat 1`, `iostat -xz 1`, `ps --sort=-%cpu` | ⬜ |
| `ip a`, `ip route`, `ping`, `traceroute` | ⬜ |
| `curl -I`, `dig +short` | ⬜ |
| `systemctl status` | 🟡 read only |
| tcpdump capture to file (`-w`, `-r`, `-C`, `-W`, filters) | 🟡 read only |
| `nohup`, `&`, `jobs`, `kill` (background jobs) | ⬜ |
| `scp`, `rsync` (copy files between servers) | ⬜ |

## Common interview scenarios

| # | Scenario | Topic | Status |
|---|---|---|---|
| 1 | User cannot SSH into a server | Linux | ✅ |
| 2 | Brute force alert, was it successful? | Linux, SIEM | ✅ |
| 3 | App cannot connect to the database (connection refused) | Network | ✅ |
| 4 | API call times out | Network | ✅ |
| 5 | Server cannot reach the internet | Network, IT support | 🟡 interview Q2 |
| 6 | Website does not open (DNS or server?) | DNS | ⬜ |
| 7 | Website gives 500, 502 or 504 | Web servers | ⬜ |
| 8 | Website is slow | Web servers, Disk/CPU | ⬜ |
| 9 | Linux server is slow | Disk/CPU/memory | 🟡 interview Q6 |
| 10 | Disk is full | Disk/CPU/memory | ⬜ |
| 11 | App keeps crashing or was killed (out of memory) | Disk/CPU/memory, Services | ⬜ |
| 12 | Service does not start after reboot | Services | ⬜ |
| 13 | Cron or backup job did not run | Services | ⬜ |
| 14 | Database is slow or has too many connections | Services | ⬜ |
| 15 | SSL certificate expired, HTTPS error | Firewall and SSL | ⬜ |
| 16 | Port is blocked by a firewall | Firewall and SSL | ⬜ |
| 17 | User account keeps getting locked | Windows and AD | ⬜ |
| 18 | User cannot log in to a Windows PC | Windows and AD | ⬜ |
| 19 | PC gets no IP or "no internet" (DHCP, IP conflict) | IT support | ⬜ |
| 20 | VPN does not connect | IT support | ⬜ |
| 21 | Email is not being delivered | IT support | ⬜ |
| 22 | Cannot reach an EC2 instance | AWS | ⬜ |
| 23 | Who changed or deleted something in AWS? | AWS | ⬜ |
| 24 | SIEM alert: true or false positive? | SIEM | ⬜ |
| 25 | "It worked yesterday, today it does not" (multi-source) | Capstone | ⬜ |

## Other practice

| Item | Status |
|---|---|
| Interview rounds | 🟡 1 done (29 Nov) |
| Playbooks | ⬜ 0 done (planned: timeout or refused, login failure or brute force, website down, server slow, server cannot reach the internet) |
| Real work story (STAR) | 🟡 first draft (VoIP line down, tcpdump capture) |
