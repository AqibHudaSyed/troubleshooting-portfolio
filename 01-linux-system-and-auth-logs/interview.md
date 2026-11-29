# Interview Answers: Linux system and auth logs

Interview questions from this topic and how I answer them. For the general method (question types, how to speak the 5 questions, security incident order) see [interview-answers.md](../interview-answers.md).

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

## 2. "auth.log shows `deploy` ran `cat /etc/shadow` and nobody on the team did it"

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
