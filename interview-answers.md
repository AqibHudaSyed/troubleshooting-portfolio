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

**Example for "What is the proof?":**

> "On **web-prod-01** (the server James cannot log in to) I run **`sudo grep james /var/log/auth.log | tail -20`** and look for the line that says why the login failed, for example **`Authentication refused: bad ownership or modes for directory /home/james`**."

That one sentence has all three parts: which server, which command, which line.

**Rule:** start with small, fast checks. tcpdump is the last tool, not the first.

## Step 3: Security incident order

| Order | Step | Example action |
|---|---|---|
| 1 | Contain | Block the attacker IP, kill their sessions, **lock** (not delete) the account |

**Contain commands (Linux):**

```
# Lock the account. usermod -L alone only blocks password logins, SSH keys can still work, so also:
sudo usermod -L deploy                    # lock the password
sudo chage -E 0 deploy                    # expire the account, this also blocks key logins
sudo usermod -s /usr/sbin/nologin deploy  # no shell for this user
sudo passwd -S deploy                     # check: shows "L" = locked
deploy L 11/24/2026 0 99999 7 -1

# Kill the user's running sessions
sudo pkill -KILL -u deploy

# Block the attacker IP
sudo ufw insert 1 deny from 198.51.100.23
# or: sudo iptables -I INPUT -s 198.51.100.23 -j DROP
```

In the cloud, also block the IP in the Security Group or NACL. Tell the team before locking a service account like `deploy`, because things that use it (like CI) will stop.
| 2 | Escalate | Tell the security team and the manager |
| 3 | Keep evidence | Copy the logs, take a snapshot |
| 4 | Investigate | How did they get in (`grep "Accepted" auth.log`)? What did they do (`grep "COMMAND=" auth.log`)? Any backdoor: new users, SSH keys, cron jobs? |
| 5 | Clean up | Remove backdoors, reset passwords, rebuild if needed |
| 6 | Prevent | Key only SSH, SSH only from VPN, fail2ban, least privilege |

---

# Answer bank

## 1. "A developer can't SSH into a server"

Type: something is broken, so I use the 5 questions.

| Question | What I say |
|---|---|
| **1. What broke?** | "First I ask the exact error, since when, and if others can log in." |
| **2. What changed?** | "I ask if anything changed on that server: permissions, users, SSH config, a reboot." |
| **3. What is different?** | "If the error is `Permission denied (publickey)` and others can log in, SSH and the network are fine. The problem is only with this user's account." |
| **4. What is the proof?** | "On that server I run `sudo grep <username> /var/log/auth.log \| tail -20` (or `/var/log/secure` on RHEL). If I see `bad ownership or modes for directory /home/<user>`, the home or `.ssh` permissions were changed, and `grep "COMMAND=" /var/log/auth.log` shows who changed them. If not, I check the usual causes: wrong key, key not in `authorized_keys`, wrong username, wrong owner or permissions on `.ssh`." |
| **5. What next?** | "Fix: home 755 or 700, `.ssh` 700, `authorized_keys` 600. Prevent: no 777, changes on production need approval." |

### Checking the usual causes (one user)

**How sshd decides:** for key login, sshd looks in the user's `~/.ssh/authorized_keys` file. Only public keys listed there can log in, like a guest list at a gate. And sshd only trusts that list if nobody except the user can change it. If others could write to it, they could add their own key and log in as that user.

| Cause | Where | Command | What to look for |
|---|---|---|---|
| Wrong username | Client | `ssh -v james@web-prod-01` | Check the user name in the command. On the server `id james` shows if the user exists. `Invalid user` in auth.log = user does not exist |
| Wrong key used | Client | `ssh -v -i ~/.ssh/id_ed25519 james@web-prod-01` | Which key is offered (see example below) |
| Key not in `authorized_keys` | Client + server | Client: `ssh-keygen -lf ~/.ssh/id_ed25519.pub`<br>Server: `sudo ssh-keygen -lf /home/james/.ssh/authorized_keys` | The fingerprint (`SHA256:...`) from the client must be in the server list. If not, add the public key to `authorized_keys` |
| Wrong permissions or owner | Server | `ls -ld /home/james /home/james/.ssh`<br>`ls -l /home/james/.ssh/authorized_keys` | See example below |
| SSH config blocks it | Server | `sudo sshd -T \| grep -Ei "pubkeyauthentication\|authorizedkeysfile\|allowusers"` | `pubkeyauthentication no` or an `allowusers` list without this user |

**`ssh -v` example (client side):**

```
$ ssh -v james@web-prod-01
debug1: Offering public key: /home/james/.ssh/id_ed25519 ED25519 SHA256:Q1w2E3r4T5y6...
debug1: Authentications that can continue: publickey
debug1: No more authentication methods to try.
james@web-prod-01: Permission denied (publickey).
```

The client offered a key, and the server did not accept it. When it works you see `debug1: Server accepts key: ...` after the "Offering" line.

**Permissions example (server side):**

```
$ ls -ld /home/james /home/james/.ssh
drwxr-xr-x 5 james james 4096 Nov  4 09:58 /home/james
drwx------ 2 james james 4096 Nov  4 09:58 /home/james/.ssh
$ ls -l /home/james/.ssh/authorized_keys
-rw------- 1 james james 98 Nov  4 09:58 /home/james/.ssh/authorized_keys
```

| Path | Good | Fix command |
|---|---|---|
| `/home/james` | `drwxr-xr-x` (755) or `drwx------` (700), owner james | `sudo chmod 755 /home/james` |
| `.ssh` | `drwx------` (700), owner james | `sudo chmod 700 /home/james/.ssh` |
| `authorized_keys` | `-rw-------` (600), owner james | `sudo chmod 600 /home/james/.ssh/authorized_keys` |
| Owner wrong on any of them | `james james` | `sudo chown -R james:james /home/james/.ssh` |

### If ALL users cannot SSH

Now it is not one account. The server, the SSH service, the network or a config change is the problem. The error message tells you where to start:

| Error on the client | Meaning | First check |
|---|---|---|
| `Connection timed out` | Packet gets no reply | Network, firewall, Security Group, or the server is down |
| `Connection refused` | Server is up, nothing listening on port 22 | SSH service is stopped or on another port |
| `Permission denied` for everyone | SSH runs, but logins are refused | Recent change to `sshd_config`, or the login system (LDAP etc.) |

| # | Where | Command | Checking |
|---|---|---|---|
| 1 | Client | `ping web-prod-01` and `nc -zv web-prod-01 22` | Is the server up, is port 22 open? |
| 2 | Cloud or VM console (SSH does not work, so use the console) | `sudo systemctl status ssh` (`sshd` on RHEL) | Is the SSH service running? |
| 3 | Console | `sudo ss -tlnp \| grep sshd` | Is it listening, and on port 22? |
| 4 | Console | `sudo sshd -t` | Is `sshd_config` valid? A typo after an edit stops SSH from starting |
| 5 | Console | `sudo journalctl -u ssh -n 50` | Why the service failed |
| 6 | Console + cloud | `sudo ufw status` / `sudo iptables -L -n`, and the Security Group | Is port 22 allowed? |
| 7 | Anyone | What changed? Config edit, patching, reboot, firewall change | |

Fix example: `sudo sshd -t` shows the config error, fix the line, then `sudo systemctl restart ssh`. Prevent: always run `sshd -t` before restarting SSH, and keep one session open while changing SSH settings so you don't lock yourself out.

## 2. "A server can't reach the internet"

Type: something is broken, so I use the 5 questions.

| Question | What I say |
|---|---|
| **1. What broke?** | "First I ask what exactly fails (apt, curl, everything?), since when, and if it is one server or all." |
| **2. What changed?** | "I ask if anything changed: network config, firewall, DNS, a reboot." |
| **3. What is different?** | "I check from the bottom up to find which layer works and which fails." (table below) |
| **4. What is the proof?** | "The first command in the table that fails shows where the problem is." |
| **5. What next?** | "I fix that layer (interface, gateway, DNS, firewall) and add a check or alert so we notice it next time." |

| # | Command | Checking |
|---|---|---|
| 1 | `ip a` | Interface is up and has an IP |
| 2 | `ip route` | There is a default gateway |
| 3 | `ping <gateway>` | Gateway is reachable |
| 4 | `ping 8.8.8.8` | Internet is reachable by IP |
| 5 | `ping google.com` or `dig google.com` | DNS works |
| 6 | `curl -I https://google.com` | HTTPS works |
| 7 | `tcpdump` | Only if the above does not explain it |

Example: `ping 8.8.8.8` works but `ping google.com` says `Temporary failure in name resolution`. So the network is fine and only DNS is broken. I check `cat /etc/resolv.conf` to see which DNS server is set, then compare `dig google.com` with `dig @8.8.8.8 google.com`. If the second one works, the configured DNS server is the problem.

## 3. "RST vs no reply in tcpdump"

Type: difference between two things. One line for each, then what I check for each.

> "RST means my packet reached the server, but nothing is listening on that port. I check on the server with `ss -tlnp` and `systemctl status <service>`.
> No reply, meaning the SYN is sent again and again, means the packet is dropped on the way. I check the firewall, Security Group, NACL, routing, and if the server is up. If I can capture on the server too and see nothing, the packet never reached it."

## 4. "auth.log shows `deploy` ran `cat /etc/shadow` and nobody on the team did it"

Type: security incident, so I stop the damage first.

| Step | What I say |
|---|---|
| **Why it is serious** | "`/etc/shadow` has the password hashes of all users, and `deploy` is a real account that is now compromised. Severity is critical." |
| **1. Contain** | "I lock the `deploy` account (lock, not delete, it is used by CI and it is evidence) with `usermod -L` and `chage -E 0`, kill its sessions with `pkill -KILL -u deploy`, and block the source IP with `ufw` or the Security Group." |
| **2. Escalate** | "I tell the security team and the manager." |
| **3. Keep evidence** | "I keep a copy of the logs and take a snapshot." |
| **4. Investigate** | "How they got in: `grep "Accepted" /var/log/auth.log`. What else they ran: `grep "COMMAND=" /var/log/auth.log`. Any backdoor: new users, SSH keys, cron jobs." |
| **5. Clean up** | "I reset all passwords and remove any backdoor." |
| **6. Prevent** | "Key only SSH, SSH only from VPN, fail2ban, and only the sudo rights `deploy` really needs." |

## 5. "Three tickets, which first?"

Type: priority. Impact + urgency, the P level, why, and the order.

> "Website 500 for all customers is P1 because all customers are affected and the business is losing money, so I take it first. One developer who can't SSH into a test server is P3 because only one person is affected and others are fine. A laptop that feels a bit slow is P4 because the user can still work. I tell the other two when I will get to them."

## 6. "Linux server is slow"

Type: something is broken, so I use the 5 questions.

| Question | What I say |
|---|---|
| **1. What broke?** | "First I ask: since when, the whole server or one app, all the time or sometimes." |
| **2. What changed?** | "Did anything change: a deploy, a new job, more users?" |
| **3. What is different?** | "I check CPU, memory and disk one by one to see which one is out of normal range." (table below) |
| **4. What is the proof?** | "The command whose output is in the problem column shows the cause, and `ps` shows which process." |
| **5. What next?** | "Fix that cause, and add monitoring or move heavy jobs out of business hours." |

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

## 7. "Tell me about a time you troubleshot an issue"

Type: my experience, so I use STAR. (My own story is kept in my private notes.)

| Part | What to say |
|---|---|
| **S**ituation | What the problem was and who it affected |
| **T**ask | What my job was in it |
| **A**ction | What **I** did: commands, tools, who I escalated to |
| **R**esult | How it ended, how long it took, and what I learned |

Keep it short, say "I" more than "we", and never claim work I did not do.
