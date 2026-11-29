# Interview Answers

How I answer troubleshooting questions in an interview. Read this together with the reading keys before an interview.

## Step 1: What type of question is it?

| Type | How it sounds | What I use |
|---|---|---|
| **Something is broken or slow** | "Website is down", "Can't SSH", "Server is slow", "API times out" | The 5 questions, spoken as actions (Step 2) |
| **Security incident** | "Someone logged in from outside", "Alert fired", "Strange user created", "Password file was read" | **Stop the damage first**: Contain, Escalate, Keep evidence, Investigate, Clean up, Prevent |
| **Difference between two things** | "RST vs no reply?", "Invalid user vs Failed password?" | One line for each, then "when I see A I check X, when I see B I check Y" |
| **Priority** | "Three tickets came in, which first?" | Impact + urgency, P level, **why**, and the order |
| **Your experience** | "Tell me about a time..." | STAR: Situation, Task, Action, Result |

**Easy way to remember:** something is broken = 5 questions. Someone got in = stop them first.

## Step 2: How to speak the 5 questions

Do not say "I will check symptoms, then logs, then root cause". Say what you will **do**.

| Question in my head | What I say out loud |
|---|---|
| What broke? | "First I ask: since when, one user or everyone, one server or all, and what is the exact error?" |
| What changed? | "Then I ask if anything changed: a deploy, patching, reboot, firewall or permission change." |
| What is different? | "I compare what works with what fails, for example port 22 works but 5432 does not." |
| What is the proof? | "On **[which server]** I run **[which command]** and look for **[which line]**." |
| What next? | "The fix is ___. To stop it from happening again, ___." |

**Rule:** start with small, fast checks. tcpdump is the last tool, not the first.

## Step 3: Security incident order

| Order | Step | Example action |
|---|---|---|
| 1 | Contain | Block the attacker IP, kill their sessions, **lock** (not delete) the account |
| 2 | Escalate | Tell the security team and the manager |
| 3 | Keep evidence | Copy the logs, take a snapshot |
| 4 | Investigate | How did they get in (`grep "Accepted" auth.log`)? What did they do (`grep "COMMAND=" auth.log`)? Any backdoor: new users, SSH keys, cron jobs? |
| 5 | Clean up | Remove backdoors, reset passwords, rebuild if needed |
| 6 | Prevent | Key only SSH, SSH only from VPN, fail2ban, least privilege |

---

# Answer bank

## 1. "A developer can't SSH into a server"

> "First I ask the exact error, since when, and if others can log in. If the error is `Permission denied (publickey)` and others can log in, SSH and the network are fine and the problem is only with this user's account.
> On that server I run `sudo grep <username> /var/log/auth.log | tail -20` (or `/var/log/secure` on RHEL).
> If I see `bad ownership or modes for directory /home/<user>`, the home or `.ssh` permissions were changed. I check `grep "COMMAND=" /var/log/auth.log` to see who changed them.
> If not, I check the usual causes: wrong key, key not in `authorized_keys`, wrong username, wrong owner or permissions on `.ssh`.
> Fix: home 755 or 700, `.ssh` 700, `authorized_keys` 600. Prevent: no 777, changes on production need approval."

## 2. "A server can't reach the internet"

> "I check from the bottom up."

| # | Command | Checking |
|---|---|---|
| 1 | `ip a` | Interface is up and has an IP |
| 2 | `ip route` | There is a default gateway |
| 3 | `ping <gateway>` | Gateway is reachable |
| 4 | `ping 8.8.8.8` | Internet is reachable by IP |
| 5 | `ping google.com` or `dig google.com` | DNS works |
| 6 | `curl -I https://google.com` | HTTPS works |
| 7 | `tcpdump` | Only if the above does not explain it |

> "If `ping 8.8.8.8` works but `ping google.com` says `Temporary failure in name resolution`, the network is fine and only DNS is broken. I check `cat /etc/resolv.conf` to see which DNS server is set, then compare `dig google.com` with `dig @8.8.8.8 google.com`. If the second one works, the configured DNS server is the problem."

## 3. "RST vs no reply in tcpdump"

> "RST means my packet reached the server, but nothing is listening on that port. I check on the server with `ss -tlnp` and `systemctl status <service>`.
> No reply, meaning the SYN is sent again and again, means the packet is dropped on the way. I check the firewall, Security Group, NACL, routing, and if the server is up. If I can capture on the server too and see nothing, the packet never reached it."

## 4. "auth.log shows `deploy` ran `cat /etc/shadow` and nobody on the team did it"

> "This is a security incident. `/etc/shadow` has the password hashes of all users, and `deploy` is a real account that is now compromised. Severity is critical.
> First I contain: lock the `deploy` account (not delete, it is used by CI and it is evidence), kill its sessions, and block the source IP. Then I escalate to the security team and keep a copy of the logs.
> Then I investigate: how they got in (`grep "Accepted" /var/log/auth.log`), what else they ran (`grep "COMMAND=" /var/log/auth.log`), and if they left a backdoor (new users, SSH keys, cron jobs).
> Then I reset all passwords, remove backdoors, and prevent it: key only SSH, SSH only from VPN, fail2ban, and only the sudo rights `deploy` really needs."

## 5. "Three tickets, which first?"

> "Website 500 for all customers is P1 because all customers are affected and the business is losing money, so I take it first. One developer who can't SSH into a test server is P3 because only one person is affected and others are fine. A laptop that feels a bit slow is P4 because the user can still work. I tell the other two when I will get to them."

## 6. "Linux server is slow"

> "First I ask: since when, the whole server or one app, all the time or sometimes, and did anything change. Then I check, in this order:"

| # | Command | What is normal | What is a problem |
|---|---|---|---|
| 1 | `uptime` + `nproc` | Load average below the number of CPUs | Load much higher than CPUs (for example 7.85 on 2 CPUs = about 4 times overloaded) |
| 2 | `top` (CPU line) | `id` (idle) has room left | `id` near 0 = CPU is full. High `wa` = waiting on disk |
| 3 | `free -h` | `available` memory left, swap mostly unused | `available` very low and swap being used = memory problem |
| 4 | `df -h` | Disks below about 80 percent | 90 to 100 percent = disk almost full |
| 5 | `vmstat 1` / `iostat -xz 1` | Low `wa`, disk `%util` not near 100 | High `wa` or `%util` near 100 = disk is the bottleneck |
| 6 | `ps aux --sort=-%cpu \| head` | No single process eating everything | One process near 100 percent CPU |
| 7 | `journalctl -u <app>`, `dmesg -T \| tail` | No errors | Errors, crashes, `Out of memory: Killed process` |

> "Example: load 7.85 on 2 CPUs, CPU idle 0.4, wait 0.8, swap unused, and `gzip` at 97 percent CPU started by `backup.sh`. So CPU is the problem, not disk or memory. A backup job is running during business hours and slowing the app. I check when it is scheduled with `crontab -l` and `ls /etc/cron.d/`. I don't kill a backup. Short fix: lower its priority with `renice`. Real fix: move the backup to night."
