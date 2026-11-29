# Linux auth.log Reading Key

`/var/log/auth.log` (Ubuntu/Debian) or `/var/log/secure` (RHEL/CentOS) records logins, SSH and sudo activity.

## Which part to read before which case

| Case | Read |
|---|---|
| Case 01: SSH login failure | 🟦 Part A (sections 1 to 6) |
| Case 02: Brute force and a new user | 🟦 Part A (sections 1 to 6) |
| Case 03: Service does not start after reboot | 🟩 Part B (sections 7 and 8) |
| All cases | 🟪 Part C (sections 9 and 10) |

---

# 🟦 PART A: auth.log

> [!NOTE]
> **Read before Case 01 (SSH login failure) and Case 02 (Brute force and a new user).** Sections 1 to 6.

## 1. Parts of a line

```
Nov  4 10:15:03 web-prod-01 sshd[2512]: Accepted publickey for james from 10.0.1.40 port 60218 ssh2
```

| Part | Value | Meaning |
|---|---|---|
| Time | `Nov  4 10:15:03` | When it happened (server time, no year) |
| Host | `web-prod-01` | Which server |
| Process[PID] | `sshd[2512]` | Which program and its process ID. **Same PID = same connection** |
| Message | `Accepted publickey for james` | What happened |
| `from 10.0.1.40` | | IP the connection came from |
| `port 60218` | | The **client's** port (random). Not port 22 |

## 2. Common SSH messages

```
$ sudo grep sshd /var/log/auth.log
Nov  4 09:52:11 web-prod-01 sshd[2211]: Accepted publickey for admin from 10.0.1.25 port 51522 ssh2: ED25519 SHA256:Xk3pQ...
Nov  4 09:52:11 web-prod-01 sshd[2211]: pam_unix(sshd:session): session opened for user admin(uid=1000) by (uid=0)
Nov  4 10:02:17 web-prod-01 sshd[2390]: Invalid user oracle from 203.0.113.45 port 40122
Nov  4 10:02:17 web-prod-01 sshd[2390]: Failed password for invalid user oracle from 203.0.113.45 port 40122 ssh2
Nov  4 10:05:30 web-prod-01 sshd[2401]: Failed password for root from 203.0.113.45 port 40188 ssh2
Nov  4 10:15:03 web-prod-01 sshd[2512]: Authentication refused: bad ownership or modes for directory /home/james
Nov  4 10:15:03 web-prod-01 sshd[2512]: Connection closed by authenticating user james 10.0.1.40 port 60218 [preauth]
Nov  4 10:21:44 web-prod-01 sshd[2601]: Accepted password for emma from 10.0.1.41 port 55012 ssh2
Nov  4 10:40:02 web-prod-01 sshd[2211]: pam_unix(sshd:session): session closed for user admin
```

| Message | Example line above | Meaning |
|---|---|---|
| `Accepted publickey for X` | 09:52:11 | X logged in with a key |
| `Accepted password for X` | 10:21:44 | X logged in with a password |
| `Failed password for X` | 10:05:30 | User exists, wrong password |
| `Invalid user X` | 10:02:17 | This user does not exist on the server |
| `Failed password for invalid user X` | 10:02:17 | The second line sshd writes for a user that does not exist |
| `Connection closed by ... [preauth]` | 10:15:03 | Connection closed **before** login was finished |
| `session opened / closed for user X` | 09:52:11 and 10:40:02 | Session started / ended after login. Same PID (2211) = same connection |
| `Authentication refused: bad ownership or modes for directory /path` | 10:15:03 | sshd thinks the folder permissions are unsafe and does not trust the key there |

## 3. `[preauth]` in simple words

| Step | What happens |
|---|---|
| 1 | Client reaches the server on port 22 (network is fine) |
| 2 | sshd checks the username |
| 3 | sshd checks the key or password (authentication) |
| 4 | Login done → `session opened` |

If it stops at step 2 or 3, the log says `[preauth]`. The network worked; the problem is the user, key, password or permissions.

```
Nov  4 10:02:17 web-prod-01 sshd[2390]: Connection closed by invalid user oracle 203.0.113.45 port 40122 [preauth]
Nov  4 10:15:03 web-prod-01 sshd[2512]: Connection closed by authenticating user james 10.0.1.40 port 60218 [preauth]
Nov  4 10:21:44 web-prod-01 sshd[2601]: Accepted password for emma from 10.0.1.41 port 55012 ssh2
```

| Line | Stopped at | Why |
|---|---|---|
| 1 | Step 2 | Username `oracle` does not exist |
| 2 | Step 3 | User `james` exists, but his key was refused |
| 3 | Did not stop | Login done, no `[preauth]` |

## 4. Login attempt patterns

```
$ grep "203.0.113.77" /var/log/auth.log
Nov 24 03:02:10 web-prod-02 sshd[3124]: Invalid user test from 203.0.113.77 port 57559
Nov 24 03:02:10 web-prod-02 sshd[3124]: Failed password for invalid user test from 203.0.113.77 port 57559 ssh2
Nov 24 03:08:05 web-prod-02 sshd[3163]: Failed password for deploy from 203.0.113.77 port 58910 ssh2
Nov 24 03:08:09 web-prod-02 sshd[3171]: Failed password for deploy from 203.0.113.77 port 41624 ssh2
Nov 24 03:08:13 web-prod-02 sshd[3176]: Failed password for deploy from 203.0.113.77 port 41526 ssh2
Nov 24 03:21:44 web-prod-02 sshd[3311]: Accepted password for deploy from 203.0.113.77 port 42543 ssh2
```

| Pattern | In the example | Meaning |
|---|---|---|
| `Invalid user X` | 03:02:10 | Wrong username, stopped at the gate |
| `Failed password for X` (many times) | 03:08:05 to 03:08:13 | Right username, guessing the password (brute force). Same gap every few seconds = a script |
| Many `Failed` then one `Accepted` from the same outside IP | 03:21:44 | Brute force **worked**. Treat as an incident |

## 5. sudo line

```
$ sudo grep sudo /var/log/auth.log
Nov  4 09:58:40 web-prod-01 sudo:    admin : TTY=pts/0 ; PWD=/home/admin ; USER=root ; COMMAND=/usr/bin/chmod -R 777 /home/james
Nov  4 09:58:40 web-prod-01 sudo: pam_unix(sudo:session): session opened for user root(uid=0) by admin(uid=1000)
Nov  4 09:58:41 web-prod-01 sudo: pam_unix(sudo:session): session closed for user root
```

Line 1 is the important one. Lines 2 and 3 only say that sudo opened and closed a root session for it.

| Field (line 1) | Value | Meaning |
|---|---|---|
| `admin` | admin | Who ran sudo |
| `TTY=pts/0` | pts/0 | Which terminal (pts = remote/SSH session) |
| `PWD` | /home/admin | Folder they were in |
| `USER=root` | root | Whose power the command ran with |
| `COMMAND` | chmod -R 777 /home/james | The exact command. Most important for audit |

To see only the commands, search for `COMMAND=`: `grep "COMMAND=" /var/log/auth.log`

If someone opens a root shell, you only see one line like `COMMAND=/usr/bin/su` or `COMMAND=/bin/bash`. The commands they run inside that shell are **not** in auth.log.

## 6. Permission numbers (for folders)

```
$ ls -ld /home/james /home/emma
drwxrwxrwx 5 james james 4096 Nov  4 09:58 /home/james
drwxr-xr-x 5 emma  emma  4096 Oct 12 14:20 /home/emma
```

How to read `drwxr-xr-x`:

| Part | Letters | Who | Number |
|---|---|---|---|
| 1st character | `d` | It is a directory (`-` = file) | |
| 2 to 4 | `rwx` | Owner | 7 |
| 5 to 7 | `r-x` | Group | 5 |
| 8 to 10 | `r-x` | Others (everyone else) | 5 |

So `/home/emma` is `755` (safe) and `/home/james` is `777` (anyone can change it, sshd will refuse his key).

| Number | Letters | On a folder |
|---|---|---|
| 7 | `rwx` | Enter, list, create/delete files |
| 6 | `rw-` | Cannot enter without `x` |
| 5 | `r-x` | Enter and list, no changes |
| 0 | `---` | Nothing |

SSH safe values: home `755` or `700`, `~/.ssh` `700`, `authorized_keys` `600`.

---

# 🟩 PART B: Services and disks

> [!TIP]
> **Read before Case 03 (Service does not start after reboot).** Sections 7 and 8.

## 7. Services: systemctl and journalctl

A service is a program that runs in the background, like `nginx`, `ssh` or an app. `systemd` starts and watches them.

### systemctl commands

| Command | What it does |
|---|---|
| `systemctl status <name>` | Is it running? Why did it stop? Last few log lines |
| `sudo systemctl start <name>` | Start it now |
| `sudo systemctl stop <name>` | Stop it now |
| `sudo systemctl restart <name>` | Stop and start |
| `sudo systemctl enable <name>` | Start it automatically at boot (does not start it now) |
| `systemctl is-enabled <name>` | `enabled` = starts at boot, `disabled` = does not |
| `sudo systemctl reset-failed <name>` | Clear the "failed" state after you fixed the cause |
| `systemctl --failed` | List all failed services |

### Reading `systemctl status`

```
$ systemctl status orders-api
× orders-api.service - Orders API
     Loaded: loaded (/etc/systemd/system/orders-api.service; enabled; vendor preset: enabled)
     Active: failed (Result: exit-code) since Sat 2026-11-28 23:06:32 IST; 10h ago
    Process: 845 ExecStart=/opt/orders/venv/bin/gunicorn -b 127.0.0.1:8080 app:app (code=exited, status=203/EXEC)
   Main PID: 845 (code=exited, status=203/EXEC)

Nov 28 23:06:32 app-03 systemd[1]: orders-api.service: Start request repeated too quickly.
Nov 28 23:06:32 app-03 systemd[1]: Failed to start Orders API.
```

| Line | Meaning |
|---|---|
| `● ` green / `× ` red at the start | Running / failed |
| `Loaded: ...; enabled;` | The unit file path, and if it starts at boot |
| `Active: active (running)` | Running fine |
| `Active: failed ... since ...` | It stopped with an error, and when |
| `Active: inactive (dead)` | Stopped, no error (someone stopped it, or it never started) |
| `ExecStart=...` | The exact program it runs |
| `status=1/FAILURE` | The program started and then exited with an error. Check its logs |
| `status=203/EXEC` | systemd could not run the program (file missing or not executable) |
| `status=200/CHDIR` | systemd could not go into the program's working folder (folder missing) |
| `Start request repeated too quickly` | systemd tried a few times and gave up |

### journalctl (service logs)

| Command | Shows |
|---|---|
| `sudo journalctl -u <name>` | All logs of one service |
| `sudo journalctl -u <name> -b` | Only since the last boot |
| `sudo journalctl -u <name> --since "1 hour ago"` | A time window. Also `--since "2026-11-28 23:00"` |
| `sudo journalctl -u <name> -n 50` | Last 50 lines |
| `sudo journalctl -f` | Live, like `tail -f` |
| `sudo journalctl -b -p err` | Only errors since boot |

Use `sudo`. Without it you only see your own user's logs.

## 8. Disks and mounts

A disk (or a partition on it) is not usable until it is **mounted** on a folder. Think of a pen drive: plugging it in is not enough, it needs a folder to open it from. That folder is the **mount point**.

| Name | Example | Meaning |
|---|---|---|
| Disk | `/dev/sdb` | The whole disk |
| Partition | `/dev/sdb1` | A part of the disk that holds a file system |
| Mount point | `/backup` | The folder where the partition is opened |

**Very important:** `mount` by hand works only until the next reboot. To mount a disk at every boot it must be in **`/etc/fstab`**. If someone forgot this, the disk is "gone" after a reboot, and the mount point is just an empty folder on the main disk.

### See the disks: `lsblk`

```
$ lsblk
NAME    MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda       8:0    0   40G  0 disk
├─sda1    8:1    0 39.9G  0 part /
└─sda15   8:15   0  106M  0 part /boot/efi
sdb       8:16   0  100G  0 disk
└─sdb1    8:17   0  100G  0 part /backup
```

`sdb1` is mounted on `/backup`. If the `MOUNTPOINTS` column is empty for a partition, it is **not mounted**.

### Which disk is a folder on: `df -h`

```
$ df -h /backup
Filesystem      Size  Used Avail Use% Mounted on
/dev/sdb1        98G   61G   33G  65% /backup
```

If you ask about a folder that is **not** a separate mount, `df` shows the disk that contains it, for example `/dev/sda1 ... Mounted on /`. That means the folder is just a normal folder on the main disk.

### Details of a partition: `blkid`

```
$ sudo blkid /dev/sdb1
/dev/sdb1: UUID="3b9f0c2e-6a71-4d8e-b5a2-91c7e4f0d6aa" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="a1b2c3d4-01"
```

`UUID` is the disk's fixed ID. Use it in `/etc/fstab`, because names like `sdb` can change between reboots.

### Disks mounted at boot: `/etc/fstab`

```
$ cat /etc/fstab
UUID=9d2a7c41-0b3e-4f6a-8c55-2e7d1f0a9b13  /          ext4  defaults         0 1
UUID=5E21-A9C3                              /boot/efi  vfat  umask=0077       0 1
UUID=3b9f0c2e-6a71-4d8e-b5a2-91c7e4f0d6aa  /backup    ext4  defaults,nofail  0 2
```

| Field | Example | Meaning |
|---|---|---|
| 1 | `UUID=3b9f...` | Which partition |
| 2 | `/backup` | Mount point (folder) |
| 3 | `ext4` | File system type |
| 4 | `defaults,nofail` | Options. `nofail` = if this disk is missing, still boot |
| 5 | `0` | Old backup flag, leave 0 |
| 6 | `2` | Order of disk check at boot (1 for `/`, 2 for others, 0 = skip) |

### Mount commands

| Command | What it does |
|---|---|
| `findmnt /backup` | Is something mounted on this folder? Empty output = no |
| `sudo mount /dev/sdb1 /backup` | Mount now (lost after reboot) |
| `sudo umount /backup` | Unmount |
| `sudo mount -a` | Mount everything in `/etc/fstab`. Run it after editing fstab to test it **before** a reboot |

---

# 🟪 PART C: For all cases

> [!IMPORTANT]
> **Useful for every case.** Sections 9 and 10.

## 9. Where Linux keeps its logs

| What | Ubuntu / Debian | RHEL / CentOS / Rocky | Notes |
|---|---|---|---|
| Logins, SSH, sudo, su, new users | `/var/log/auth.log` | `/var/log/secure` | First place for any login problem |
| General system messages | `/var/log/syslog` | `/var/log/messages` | Services starting and stopping, most other messages |
| Kernel messages | `/var/log/kern.log` | in `/var/log/messages` | Also `dmesg`. Disk errors, out of memory kills |
| Cron jobs | in `/var/log/syslog` | `/var/log/cron` | `grep CRON` on Ubuntu |
| Package installs | `/var/log/dpkg.log`, `/var/log/apt/` | `/var/log/dnf.log` (`yum.log` on older) | What was installed or updated, and when |
| Boot | `/var/log/boot.log` | `/var/log/boot.log` | Problems during start up |
| Audit (if auditd is on) | `/var/log/audit/audit.log` | `/var/log/audit/audit.log` | Detailed security events |
| Nginx | `/var/log/nginx/access.log`, `error.log` | same | |
| Apache | `/var/log/apache2/` | `/var/log/httpd/` | Different folder name |
| MySQL / PostgreSQL | `/var/log/mysql/`, `/var/log/postgresql/` | `/var/log/mysqld.log`, `/var/lib/pgsql/data/log/` | Depends on version and setup |
| Firewall | `/var/log/ufw.log` | in `/var/log/messages` (firewalld) | |
| fail2ban | `/var/log/fail2ban.log` | same | Which IPs were banned |

### Login history files (binary, read them with a command)

| File | Command | Shows |
|---|---|---|
| `/var/log/wtmp` | `last` | Successful logins and reboots |
| `/var/log/btmp` | `sudo lastb` | Failed logins |
| `/var/log/lastlog` | `lastlog` | Last login time of every user |

```
$ last -n 3
emma     pts/1        10.0.1.41        Tue Nov  4 10:21   still logged in
admin    pts/0        10.0.1.25        Tue Nov  4 09:52 - 10:40  (00:48)
reboot   system boot  6.8.0-45-generic Tue Nov  4 08:00   still running

$ sudo lastb -n 2
root     ssh:notty    203.0.113.45     Tue Nov  4 10:05 - 10:05  (00:00)
oracle   ssh:notty    203.0.113.45     Tue Nov  4 10:02 - 10:02  (00:00)
```

Columns: user, terminal, from IP, login time, logout time (and how long). `ssh:notty` in `lastb` means a failed SSH login.

### systemd journal

Most modern systems also keep logs in the systemd journal. Read them with `journalctl`:

| Command | Shows |
|---|---|
| `journalctl -u ssh` (Ubuntu) / `-u sshd` (RHEL) | Logs of one service |
| `journalctl -f` | Live logs, like `tail -f` |
| `journalctl --since "1 hour ago"` | Logs from a time window |
| `journalctl -p err` | Only errors |

## 10. What to focus on and what to ignore

| Priority | Field | Why |
|---|---|---|
| High | Message | What happened: accepted, failed, invalid, refused |
| High | Username + source IP | Who tried, and from where (inside or outside the network) |
| High | Time | What happened first. Find the change before the problem |
| High | PID | Connects lines that belong to the same connection |
| Medium | `COMMAND` in sudo lines | Shows exactly what an admin changed |
| Low | Client port (`port 60218`) | Random number picked by the client. Rarely needed |
| Ignore for now | `ssh2`, key fingerprint (`SHA256:...`), `uid=`, `pam_unix(...)` part | Only needed in deep audits, for example to prove which key was used |

## Sources I learned from

| Source | Link |
|---|---|
| sshd_config manual (see `StrictModes`, `PasswordAuthentication`) | https://man.openbsd.org/sshd_config |
| Ubuntu Server docs: OpenSSH server | https://documentation.ubuntu.com/server/how-to/security/openssh-server |
| systemctl manual | https://man7.org/linux/man-pages/man1/systemctl.1.html |
| journalctl manual | https://man7.org/linux/man-pages/man1/journalctl.1.html |
| systemd exit codes like `200/CHDIR`, `203/EXEC` (section "Process exit codes") | https://man7.org/linux/man-pages/man5/systemd.exec.5.html |
| fstab manual | https://man7.org/linux/man-pages/man5/fstab.5.html |
| lsblk manual | https://man7.org/linux/man-pages/man8/lsblk.8.html |

