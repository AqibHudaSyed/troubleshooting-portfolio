# Interview Answers: Disk, CPU, memory, processes

Interview questions from this topic and how I answer them. For the general method (question types, how to speak the 5 questions, security incident order) see [interview-answers.md](../interview-answers.md).

## 1. "Linux server is slow"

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
