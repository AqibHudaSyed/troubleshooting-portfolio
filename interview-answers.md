# Interview Answers

How I answer troubleshooting questions in an interview. This page has the general method. The questions and answers for each topic are in that topic's folder.

## Answers by topic

| Topic | Interview answers |
|---|---|
| 01 Linux system and auth logs | [01-linux-system-and-auth-logs/interview.md](01-linux-system-and-auth-logs/interview.md) |
| 02 Network and tcpdump | [02-network-and-tcpdump/interview.md](02-network-and-tcpdump/interview.md) |
| 05 Disk, CPU, memory, processes | [05-disk-cpu-memory-processes/interview.md](05-disk-cpu-memory-processes/interview.md) |

Before an interview: read this page once, then for each topic read its reading key and its interview.md.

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

# General questions

## "Three tickets, which first?"

Type: priority. Impact + urgency, the P level, why, and the order.

> "Website 500 for all customers is P1 because all customers are affected and the business is losing money, so I take it first. One developer who can't SSH into a test server is P3 because only one person is affected and others are fine. A laptop that feels a bit slow is P4 because the user can still work. I tell the other two when I will get to them."

More detail: [priority-and-severity.md](priority-and-severity.md)

## "Tell me about a time you troubleshot an issue"

Type: my experience, so I use STAR. (My own story is kept in my private notes.)

| Part | What to say |
|---|---|
| **S**ituation | What the problem was and who it affected |
| **T**ask | What my job was in it |
| **A**ction | What **I** did: commands, tools, who I escalated to |
| **R**esult | How it ended, how long it took, and what I learned |

Keep it short, say "I" more than "we", and never claim work I did not do.
