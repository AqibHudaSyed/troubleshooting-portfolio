# Web Servers and HTTP Reading Key

A website is a chain of parts. When it is slow or down, my job is to find **which part** of the chain is the problem, then read the logs of that part.

## Which part to read before which case

| Case | Read |
|---|---|
| Interview: website is slow | 🟦 Part A (sections 1 to 8) |
| Case 01 and Case 02 (web) | 🟦 Part A (sections 1 to 8) |

---

# 🟦 PART A: Website slow or down

> [!NOTE]
> **Read before the "website slow" interview and the web cases.** Sections 1 to 8.

## 1. The layers (use this in every case)

Every request passes through these layers, one after the other:

```
User → DNS → Network → nginx → App → Database
                 Server underneath: CPU / RAM / Disk
```

| Layer | What it does | If this layer is the problem |
|---|---|---|
| User | Browser, laptop, office Wi-Fi | Only one user or one office is slow |
| DNS | Turns `shop.example.com` into an IP | Site takes long to "start", or does not open at all |
| Network | Carries packets from user to server | Slow or lost packets, timeouts for everyone |
| nginx | Web server. Takes the request and passes it to the app | 502 / 504 errors, nginx error.log has lines |
| App | The code (Node, Python, Java, PHP) that builds the page | Slow pages, app errors in its journal or log |
| Database | Stores the data the app asks for | One page (search, checkout) very slow, slow query log |
| Server (CPU / RAM / Disk) | The machine all of this runs on | Everything on that server is slow |

> [!TIP]
> Do not jump to one layer. First find **which layer** is slow (section 2), then go to that layer's logs. The same idea works for SSH, DNS, network and cloud cases: list the layers, then check them one by one.

## 2. Find the slow layer with `curl` timing

Run this from your laptop or from another server:

```
curl -o /dev/null -s -w "dns:%{time_namelookup} connect:%{time_connect} first_byte:%{time_starttransfer} total:%{time_total}\n" https://shop.example.com
```

| Part | Meaning |
|---|---|
| `-o /dev/null` | Throw away the page body, we only want the times |
| `-s` | Silent, no progress bar |
| `-w "..."` | Print these timing values after the request |

Each value is the time **from the start** in seconds, so the numbers always grow.

| Value | What it measures | Normal |
|---|---|---|
| `dns` | Name to IP lookup done | Under 0.1 s |
| `connect` | TCP connection to the server done | Under 0.1 s more than `dns` |
| `first_byte` | Server sent the first byte of the answer | Under 0.5 s |
| `total` | Whole page received | A little more than `first_byte` |

**Example 1: server side is slow**
```
dns:0.012 connect:0.045 first_byte:4.850 total:4.910
```
DNS and connect are fast. The server took about 4.8 s to start answering. So the problem is in **nginx, App, Database or the server** (sections 3 to 7).

**Example 2: DNS is slow**
```
dns:3.204 connect:3.240 first_byte:3.410 total:3.460
```
Almost all the time is in `dns`. Check DNS: `dig shop.example.com` and `cat /etc/resolv.conf`.

**Example 3: network is slow**
```
dns:0.010 connect:2.950 first_byte:3.100 total:3.200
```
DNS is fast, but connecting took about 3 s. Check the network: `ping`, `traceroute`, firewall, or a capture with tcpdump.

**Example 4: big page, slow download**
```
dns:0.011 connect:0.040 first_byte:0.210 total:6.700
```
The server answered fast, but the page took long to download. The page is too heavy (big images or files) or the user's bandwidth is low.

## 3. nginx error.log

**Where:** `/var/log/nginx/error.log`

**When I read it:** first, when users see errors (502, 504, 500) or the site is slow and `first_byte` is high. It tells me **why** nginx had a problem.

```
sudo tail -50 /var/log/nginx/error.log
```

Example line:
```
2026/11/29 10:15:32 [error] 1234#1234: *5678 upstream timed out (110: Connection timed out) while reading response header from upstream, client: 203.0.113.45, server: shop.example.com, request: "GET /checkout HTTP/1.1", upstream: "http://127.0.0.1:8080/checkout", host: "shop.example.com"
```

| Part | Meaning |
|---|---|
| `2026/11/29 10:15:32` | Date and time |
| `[error]` | Level. Others: `[warn]`, `[crit]`, `[alert]`, `[emerg]` |
| `1234#1234` | nginx process ID and thread |
| `*5678` | Connection number |
| `upstream timed out (110: ...)` | **The message. This is the main part** |
| `client: 203.0.113.45` | User IP |
| `request: "GET /checkout ..."` | Which page |
| `upstream: "http://127.0.0.1:8080/..."` | The app nginx was waiting for |

"Upstream" means the app behind nginx.

**Common error.log messages, what they mean, and the fix:**

| Message | User sees | Meaning | What I check and fix |
|---|---|---|---|
| `upstream timed out (110: Connection timed out)` | 504 or very slow | App is running but did not answer in time | App is slow. Check the app journal (section 6), the DB slow log (section 7), and the server (section 5). Fix the slow part. Raising `proxy_read_timeout` only hides the problem |
| `connect() failed (111: Connection refused) while connecting to upstream` | 502 | Nothing is listening on the app port. App is down | `systemctl status <app>`, `ss -tlnp \| grep 8080`. Start the app, then find why it stopped in its journal |
| `no live upstreams while connecting to upstream` | 502 | All app servers are marked down | Check every app server in the upstream list |
| `upstream prematurely closed connection` | 502 | App crashed or closed the connection in the middle | App journal for crash or out of memory (`dmesg \| grep -i oom`) |
| `open() "/var/www/html/favicon.ico" failed (2: No such file or directory)` | 404 | File is missing | Usually noise (favicon, robots.txt). Ignore unless a real page is missing |
| `... failed (13: Permission denied)` | 403 | nginx user cannot read the file | `ls -l` on the file and folder. Fix permissions or owner |
| `client intended to send too large body` | 413 | Upload is bigger than allowed | Raise `client_max_body_size` if the upload is valid |
| `worker_connections are not enough` | Slow, refused | Too many connections for nginx | Raise `worker_connections` in nginx.conf, check for a traffic spike |

After any nginx config change:
```
sudo nginx -t
sudo systemctl reload nginx
```
```
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```
`nginx -t` checks the config first. Never reload if it shows an error.

## 4. nginx access.log

**Where:** `/var/log/nginx/access.log`

**When I read it:** to see **what** happened: which pages, which status codes, how many requests, from which IPs, and **since when**. error.log says why, access.log says what and when.

```
sudo tail -20 /var/log/nginx/access.log
```

Example line (default "combined" format):
```
203.0.113.45 - - [29/Nov/2026:10:15:32 +0000] "GET /checkout HTTP/1.1" 504 167 "https://shop.example.com/cart" "Mozilla/5.0 (Windows NT 10.0; Win64; x64)"
```

| Field | Value | awk column | Meaning |
|---|---|---|---|
| Client IP | `203.0.113.45` | `$1` | Who made the request |
| Time | `[29/Nov/2026:10:15:32 +0000]` | `$4` | When |
| Method | `"GET` | `$6` | GET, POST, etc. |
| Path | `/checkout` | `$7` | Which page |
| Status | `504` | `$9` | Result code |
| Size | `167` | `$10` | Bytes sent back |
| Referer | `"https://shop.example.com/cart"` | | Page the user came from |
| User agent | `"Mozilla/5.0 ..."` | | Browser or bot |

> [!IMPORTANT]
> The default format has **no response time**. Many teams add `$request_time` at the end, like `rt=4.812`. If you see `rt=` in a line, that is how long nginx took to answer, in seconds.

**Status codes to know:**

| Code | Meaning | Where to look |
|---|---|---|
| 200 | OK | Normal |
| 301 / 302 | Redirect | Normal |
| 403 | Forbidden | Permissions, nginx rules |
| 404 | Not found | Wrong URL or missing file |
| 499 | User closed the page before nginx answered (nginx only) | Page too slow, users gave up |
| 500 | App error | App log |
| 502 | Bad gateway: app down or crashed | error.log `connect() failed` + app status |
| 503 | Service unavailable: overloaded or maintenance | Rate limit, maintenance, load |
| 504 | Gateway timeout: app too slow | error.log `upstream timed out` + app + DB |

**Useful commands:**

Count status codes:
```
sudo awk '{print $9}' /var/log/nginx/access.log | sort | uniq -c | sort -rn
```
```
  48211 200
   1730 504
    912 302
    211 404
     96 499
```
A lot of 504 and 499 means the app is too slow and users are leaving.

When did the 504s start (first one):
```
sudo grep '" 504 ' /var/log/nginx/access.log | head -1
```
```
203.0.113.77 - - [29/Nov/2026:09:58:04 +0000] "GET /checkout HTTP/1.1" 504 167 "-" "Mozilla/5.0"
```
The problem started at about 09:58. Now ask: what changed at 09:58? (deploy, cron job, backup, traffic).

Which pages fail:
```
sudo awk '$9 == 504 {print $7}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head
```
```
   1690 /checkout
     40 /search
```
Mostly `/checkout`. So one page is slow, not the whole site. That points to the app code or the DB query behind that page.

Top client IPs (traffic spike or bot):
```
sudo awk '{print $1}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head -5
```
```
  21544 198.51.100.23
    612 203.0.113.45
    588 203.0.113.77
```
One IP with far more requests than others can be a bot or an attack. Fix: block or rate limit it (`limit_req` in nginx, or `sudo ufw insert 1 deny from 198.51.100.23`).

## 5. Server checks (CPU, RAM, Disk)

If everything on the server is slow, check the machine itself.

| Command | Example output | Normal | Problem | How to fix |
|---|---|---|---|---|
| `uptime` + `nproc` | `load average: 7.90, 7.40, 6.10` and `2` | Load at or below CPU count | Load 7.9 on 2 CPUs, CPU is overloaded | Find the process in `top` (next row) |
| `top` (header line) | `%Cpu(s): 97.0 us, 1.0 sy, 0.0 ni, 2.0 id, 0.0 wa` | `id` high | `id` near 0 and `us` high = a process is eating CPU. `wa` high = waiting for disk | Busy process: stop it, `renice` it, or move it out of business hours. More users than CPU: add CPU or another server |
| `ps aux --sort=-%cpu \| head -5` | `root 4321 95.0 ... gzip -9 /backup/db.sql` | No single process near 100% | One process at 95% | If it is a cron job (`crontab -l`), move it to night time |
| `free -h` | `Mem: total 3.8Gi used 3.6Gi available 120Mi` and `Swap: used 1.9Gi` | `available` is a good part of total, swap near 0 | Very low `available` and swap in use = out of RAM, everything slows down | Find the big process (`ps aux --sort=-%mem \| head`), restart a leaking app, add RAM |
| `df -h` | `/dev/sda1 50G 49G 1.0G 98% /` | Under 80% | 90 to 100% full, app cannot write logs or temp files | Find big files (`sudo du -sh /var/log/* \| sort -h`), clean old logs, set up logrotate, add disk |
| `iostat -x 1 3` | `sda ... %util 99.5` | `%util` low | Near 100% = disk is the bottleneck | Find the process doing heavy reads or writes, move it, use a faster disk |

## 6. App logs

If nginx says `upstream timed out` or `connect() failed`, the app is the next layer.

```
sudo systemctl status orders-api
sudo journalctl -u orders-api -n 50 --no-pager
```

Example lines:
```
Nov 29 10:15:30 web-01 orders-api[2211]: WARN request /checkout took 8423 ms
Nov 29 10:15:31 web-01 orders-api[2211]: ERROR DB pool exhausted: timeout waiting for connection after 5000 ms
```

| What you see | Meaning | Fix |
|---|---|---|
| `request ... took 8423 ms` | The app is slow on this page | Look at what the page does, usually a DB call (section 7) |
| `DB pool exhausted` / `too many connections` | The app is waiting for a free DB connection | Slow queries are holding connections. Fix the slow query. Raise the pool size only if the DB can handle it |
| `OutOfMemory` / `Killed` / exit `9/KILL` | App ran out of RAM and was killed | `dmesg \| grep -i oom`, fix the memory leak, add RAM, restart the app |
| `active (running)` and no errors | App looks fine | Go to the DB layer or the server layer |
| `failed` / `inactive (dead)` | App is down (nginx gives 502) | Read the journal for the reason, fix it, start the app |

## 7. Database slow query log

If one page is slow and the app log shows long DB calls, check the DB.

**MySQL / MariaDB** slow query log (path set in the MySQL config, often `/var/log/mysql/mysql-slow.log`):
```
# Time: 2026-11-29T10:15:30.112233Z
# Query_time: 8.412  Lock_time: 0.000  Rows_sent: 20  Rows_examined: 1850000
SELECT * FROM orders WHERE customer_email = 'a@example.com';
```

| Field | Meaning |
|---|---|
| `Query_time: 8.412` | The query took 8.4 seconds |
| `Rows_examined: 1850000` | It read 1.85 million rows |
| `Rows_sent: 20` | To return only 20 rows |

Reading 1.85 million rows to send 20 means the table has **no index** on `customer_email`. Fix: the DBA adds an index on that column, then the query takes milliseconds.

**PostgreSQL** (when `log_min_duration_statement` is set):
```
2026-11-29 10:15:30 UTC [3344] LOG:  duration: 8412.553 ms  statement: SELECT * FROM orders WHERE customer_email = 'a@example.com';
```
Same meaning: this statement took 8.4 seconds.

## 8. Fix and prevent

| Root cause | Fix now | Prevent |
|---|---|---|
| Heavy cron job or backup in business hours | Stop or `renice` it | Move the job to night time |
| Slow DB query, no index | Add the index (with the DBA) | Review slow query log every week |
| Traffic spike or bot | Rate limit or block the IP | `limit_req` in nginx, CDN or WAF |
| Not enough CPU or RAM | Restart the leaking app, scale up | Monitoring and alerts on CPU, RAM, disk |
| Disk full | Clean old logs and temp files | logrotate, disk alert at 80% |
| Bad deploy | Roll back to the last good version | Test before deploy, deploy in quiet hours |

> [!TIP]
> One line to remember: **Ask first → curl tells you which layer is slow → read that layer's logs → fix it and stop it from happening again.**

## Sources I learned from

| Source | Link |
|---|---|
| nginx docs: log module (access.log format) | https://nginx.org/en/docs/http/ngx_http_log_module.html |
| nginx docs: proxy module (`proxy_read_timeout`) | https://nginx.org/en/docs/http/ngx_http_proxy_module.html |
| nginx docs: debugging and error log | https://nginx.org/en/docs/ngx_core_module.html#error_log |
| curl manual (`-w` write-out values) | https://curl.se/docs/manpage.html |
| MDN: HTTP status codes | https://developer.mozilla.org/en-US/docs/Web/HTTP/Status |
| MySQL docs: slow query log | https://dev.mysql.com/doc/refman/8.0/en/slow-query-log.html |
| PostgreSQL docs: `log_min_duration_statement` | https://www.postgresql.org/docs/current/runtime-config-logging.html |
