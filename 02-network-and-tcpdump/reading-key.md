# tcpdump Reading Key

tcpdump is a command-line tool that captures network packets going in and out of a machine. It is useful on servers where there is no GUI. You can save the capture as a `.pcap` file and open it later in Wireshark.

## Which part to read before which case

| Case | Read |
|---|---|
| Case 01: App cannot reach database | 🟦 Part A (sections 1 to 9) |
| Case 02: API timeout, no reply | 🟦 Part A (sections 1 to 9) |
| Case 03: Server cannot reach the internet | 🟩 Part B (sections 10 and 11) |

---

# 🟦 PART A: Reading tcpdump output

> [!NOTE]
> **Read before Case 01 (App cannot reach database) and Case 02 (API timeout, no reply).** Sections 1 to 9.

## 1. Most used options

| Option | What it does |
|---|---|
| `-D` | List the network interfaces you can capture on |
| `-i eth0` / `-i any` | Capture on one interface / on all interfaces |
| `-c 20` | Stop after 20 packets |
| `-n` | Do not turn IPs into hostnames |
| `-nn` | Do not turn IPs or ports into names (shows `443`, not `https`). Best for troubleshooting |
| `-w file.pcap` | Save packets to a file (nothing is printed on screen) |
| `-r file.pcap` | Read a saved file (no sudo needed) |
| `-v`, `-vv`, `-vvv` | Show more detail (IP header: TTL, ID, flags, total length) |
| `-A` | Show packet content as text (useful for plain HTTP) |
| `-X` | Show packet content in hex + text |
| `-e` | Show Ethernet (MAC) header |
| `-S` | Show full (absolute) sequence numbers instead of relative ones |
| `-s0` | Capture the full packet (use it if output ends with `[|proto]`) |

Capturing needs `sudo`. Press `Ctrl+C` to stop.

## 2. Filters

| Filter | Example | Meaning |
|---|---|---|
| `host` | `host 10.0.2.20` | Traffic to or from this IP |
| `src` / `dst` | `src 10.0.2.10` | Only traffic from / to this IP |
| `net` | `net 10.0.2.0/24` | Traffic of a whole subnet |
| `port` | `port 443` | Traffic on this port (either side) |
| `portrange` | `portrange 8000-8100` | A range of ports |
| Protocol | `tcp`, `udp`, `icmp`, `arp` | Only this protocol |
| `and`, `or`, `not` | `host 10.0.2.20 and not port 22` | Combine filters |

Use quotes when you use brackets: `"port 5432 and (src 10.0.2.10 or src 10.0.2.20)"`

Good habit: `sudo tcpdump -i eth0 -nn -w case.pcap host <ip>`. Capture to a file first, read later.

## 3. Reading a TCP line

```
10:41:02.101512 IP 10.0.2.10.51344 > 10.0.2.20.5432: Flags [S], seq 2873401123, win 64240, options [mss 1460,sackOK,TS val 401223 ecr 0,nop,wscale 7], length 0
```

| Part | Value | Meaning |
|---|---|---|
| Time | `10:41:02.101512` | When the packet was seen (local clock, microseconds) |
| `IP` | `IP` | IPv4 (`IP6` = IPv6) |
| Source | `10.0.2.10.51344` | IP + port. The **last number after the dot is the port** |
| `>` | | Direction of the packet |
| Destination | `10.0.2.20.5432` | IP + port (5432 = PostgreSQL) |
| `Flags [S]` | | TCP flags (see table below) |
| `seq` | `2873401123` | Sequence number: which bytes this packet carries |
| `ack` | | Next byte I expect from the other side |
| `win` | `64240` | How much data the sender can receive right now (buffer space) |
| `options` | `mss, sackOK, TS, wscale` | Extra TCP settings, mostly seen in SYN packets |
| `length` | `0` | Size of the **data (payload)** only, not headers |

### TCP flags

| Flag | Short name | Full name | Meaning in simple words |
|---|---|---|---|
| `[S]` | SYN | Synchronize | "I want to start a connection" |
| `[S.]` | SYN-ACK | Synchronize + Acknowledge | "OK, I accept your connection" |
| `[.]` | ACK | Acknowledge | "I got your packet" |
| `[P.]` | PSH-ACK | Push + Acknowledge | "Here is some data, please use it now" |
| `[F.]` | FIN-ACK | Finish + Acknowledge | "I am done, let's close nicely" |
| `[R]` / `[R.]` | RST / RST-ACK | Reset | "Stop, I am not accepting this connection" |
| `[U]` | URG | Urgent | "This data is urgent" (rare) |

The dot `.` always means ACK.

### seq and ack in simple words

- The first packet shows big absolute numbers. After that tcpdump shows **relative** numbers (starting from 1) so they are easy to read.
- `seq 1:113` = this packet carries bytes 1 to 112 → `length 112`.
- `ack 113` from the other side = "I received everything up to 112, send byte 113 next."

### SYN options

| Option | Meaning |
|---|---|
| `mss 1460` | Biggest data chunk this side can receive in one packet |
| `sackOK` | Selective ACK allowed (resend only the missing pieces) |
| `TS val / ecr` | Timestamps, used to measure round-trip time |
| `wscale 7` | Window scaling. Lets the window grow beyond 64 KB |
| `nop` | Padding, ignore it |

## 4. Extra fields with `-v`

Without `-v` you get one line per packet. With `-v` tcpdump also prints the IP header, and the packet takes two lines.

**Without `-v`:**

```
$ sudo tcpdump -i eth0 -nn host 10.0.2.20
10:41:02.101512 IP 10.0.2.10.51344 > 10.0.2.20.5432: Flags [S], seq 2873401123, win 64240, options [mss 1460,sackOK,TS val 401223 ecr 0,nop,wscale 7], length 0
```

**With `-v` (same packet):**

```
$ sudo tcpdump -i eth0 -nn -v host 10.0.2.20
10:41:02.101512 IP (tos 0x0, ttl 64, id 9792, offset 0, flags [DF], proto TCP (6), length 60)
    10.0.2.10.51344 > 10.0.2.20.5432: Flags [S], cksum 0x1c2f (correct), seq 2873401123, win 64240, options [mss 1460,sackOK,TS val 401223 ecr 0,nop,wscale 7], length 0
```

Line 1 is the IP header (new). Line 2 is the same TCP part as before.

| Field (line 1) | Value | Meaning |
|---|---|---|
| `tos 0x0` | 0x0 | Type of service. Normal traffic is 0x0. Ignore for now |
| `ttl 64` | 64 | Hops left before the packet is dropped. Linux starts at 64, Windows at 128, so it gives a hint about the sender's OS |
| `id 9792` | 9792 | Number used to put fragments back together |
| `offset 0` | 0 | Position of this piece if the packet was split. 0 = not split |
| `flags [DF]` | DF | Don't Fragment |
| `proto TCP (6)` | TCP | Layer 4 protocol. TCP = 6, UDP = 17, ICMP = 1 |
| `length 60` | 60 | Size of the **whole IP packet** with headers (20 IP + 40 TCP here). Not the same as `length 0` at the end, which is only data |
| `cksum ... (correct)` (line 2) | correct | Checksum is fine. `incorrect` on the sending machine is usually normal (the network card fills it later) |

Reference: the tcpdump manual says `-v` prints the time to live, identification, total length and options of an IP packet (https://man.freebsd.org/tcpdump). The TTL starting values and protocol numbers are general networking facts, not tcpdump specific.

## 5. Other common lines

### DNS

```
$ sudo tcpdump -i eth0 -nn port 53
10:41:02.100211 IP 10.0.2.10.48211 > 10.0.0.2.53: 4521+ A? db.internal. (29)
10:41:02.101034 IP 10.0.0.2.53 > 10.0.2.10.48211: 4521 1/0/0 A 10.0.2.20 (45)
10:45:10.220110 IP 10.0.2.10.39012 > 10.0.0.2.53: 7788+ A? db.interal. (28)
10:45:10.221045 IP 10.0.0.2.53 > 10.0.2.10.39012: 7788 NXDomain 0/1/0 (103)
```

Line 1 (question from the app server to the DNS server):

| Part | Meaning |
|---|---|
| `10.0.2.10.48211 > 10.0.0.2.53` | App server (random port 48211) asks the DNS server on port 53 |
| `4521` | Query ID. The reply will have the same ID, that is how you match them |
| `+` | Recursion wanted ("find the answer for me") |
| `A?` | "Give me the IPv4 address". `AAAA?` = IPv6, `MX?` = mail server |
| `db.internal.` | The name asked for. The dot at the end is normal |
| `(29)` | Size of the DNS message in bytes. Ignore |

Line 2 (answer):

| Part | Meaning |
|---|---|
| `4521` | Same ID, so this is the answer to line 1 |
| `1/0/0` | 1 answer / 0 authority / 0 additional records |
| `A 10.0.2.20` | The answer: db.internal is 10.0.2.20 |

Lines 3 and 4: someone typed `db.interal` (spelling mistake). The answer is `NXDomain`, which means the name does not exist. Another error you may see is `ServFail`, which means the DNS server itself failed.

### ICMP (ping)

```
$ sudo tcpdump -i eth0 -nn icmp
11:02:01.000100 IP 10.0.2.10 > 8.8.8.8: ICMP echo request, id 3, seq 1, length 64
11:02:01.012400 IP 8.8.8.8 > 10.0.2.10: ICMP echo reply, id 3, seq 1, length 64
11:05:20.300100 IP 10.0.2.20 > 10.0.2.10: ICMP 10.0.2.20 udp port 53 unreachable, length 36
```

| Line | Meaning |
|---|---|
| 1 | Ping going out to 8.8.8.8. ICMP has no ports, so the IPs have no `.port` at the end |
| 2 | Ping reply came back after about 12 ms (000100 to 012400) |
| 3 | 10.0.2.20 says "nothing is listening on UDP port 53 here". For UDP this is like a TCP RST |

### ARP

```
$ sudo tcpdump -i eth0 -nn arp
11:10:00.000100 ARP, Request who-has 10.0.2.1 tell 10.0.2.10, length 28
11:10:00.000400 ARP, Reply 10.0.2.1 is-at 0a:1b:2c:3d:4e:5f, length 28
```

| Line | Meaning |
|---|---|
| 1 | 10.0.2.10 asks: "Who has 10.0.2.1 (the gateway)? Tell me your MAC address" |
| 2 | Gateway answers with its MAC address. If you see only requests and no reply, the gateway is down or on another network |

## 6. Footer after Ctrl+C

```
^C
10 packets captured
10 packets received by filter
0 packets dropped by kernel
```

| Line | Meaning |
|---|---|
| `packets captured` | Packets that matched the filter and were shown or saved |
| `received by filter` | Packets the filter checked |
| `dropped by kernel` | Packets lost because tcpdump was too slow. If this is high, your capture is not complete |

All examples on this page use made up IPs and names, in the same format that tcpdump prints.

## 7. Ports

| Range | Type |
|---|---|
| 0-1023 | Well-known (22 SSH, 53 DNS, 80 HTTP, 443 HTTPS) |
| 1024-49151 | Registered (3306 MySQL, 5432 PostgreSQL, 5060 SIP) |
| 49152-65535 | Ephemeral, random client-side ports |

## 8. Normal vs problem patterns

| What you see | What it usually means |
|---|---|
| `[S]` → `[S.]` → `[.]` → `[P.]` data → `[F.]` | Healthy connection |
| `[S]` → `[R.]` back from server | Server is up but **nothing is listening on that port** (or it rejects actively) |
| `[S]` repeated, no reply at all | Packet is being **dropped**: firewall/security group, routing, or host down |
| `[S]` → `[S.]` then later `[R]` | Connection made, then reset by the app or a middle device |
| DNS query with no reply | DNS server not reachable / UDP 53 blocked |
| DNS reply `NXDomain` | Wrong name or missing record |
| `ICMP host unreachable` | A router says it cannot reach the host |

## 9. What to focus on and what to ignore

| Priority | Field | Why |
|---|---|---|
| High | Flags | Tells if the connection was made, refused, or dropped. Most answers are here |
| High | Source and destination IP + port | Who is talking to whom, and on which port |
| High | Time | Did a reply come, and how fast |
| Medium | `length` | Was data sent, or only control packets |
| Low | `seq`, `ack` | Useful for packet loss and retransmission problems |
| Ignore for now | `win`, `mss`, `sackOK`, `TS val`, `ecr`, `nop`, `wscale` | Needed only for slow transfer or performance problems |

---

# 🟩 PART B: Network checks, capture and copy

> [!TIP]
> **Read before Case 03 (Server cannot reach the internet).** Sections 10 and 11.

## 10. Basic network checks (before tcpdump)

Check from the bottom up. Stop at the first step that fails, that is where the problem is.

### `ip a`: does the server have an IP?

```
$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    inet 127.0.0.1/8 scope host lo
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc mq state UP group default qlen 1000
    link/ether 0a:4f:1c:22:9b:01 brd ff:ff:ff:ff:ff:ff
    inet 10.0.5.20/24 brd 10.0.5.255 scope global eth0
```

| Part | Meaning |
|---|---|
| `lo` | Loopback, the server talking to itself (127.0.0.1). Always there |
| `eth0` | The real network card |
| `state UP` | Card is up. `DOWN` = cable / card / config problem |
| `inet 10.0.5.20/24` | The server's IP and network size. No `inet` line = no IP |

### `ip route`: is there a way out?

```
$ ip route
default via 10.0.5.1 dev eth0
10.0.5.0/24 dev eth0 proto kernel scope link src 10.0.5.20
```

| Line | Meaning |
|---|---|
| `default via 10.0.5.1` | Traffic for everything outside the local network goes to the gateway 10.0.5.1. **No `default` line = no internet** |
| `10.0.5.0/24 dev eth0` | Local network, reached directly |

### `ping`: can I reach it?

```
$ ping -c 2 10.0.5.1
64 bytes from 10.0.5.1: icmp_seq=1 ttl=64 time=0.41 ms
64 bytes from 10.0.5.1: icmp_seq=2 ttl=64 time=0.38 ms
2 packets transmitted, 2 received, 0% packet loss

$ ping -c 2 8.8.8.8
2 packets transmitted, 0 received, 100% packet loss
```

| Result | Meaning |
|---|---|
| Replies, `0% packet loss` | Reachable |
| `100% packet loss` | No reply. Blocked or unreachable (some servers also block ping on purpose) |
| `Destination Host Unreachable` | A router says it cannot reach that host |
| `Temporary failure in name resolution` | The **name** could not be turned into an IP. DNS problem, not network |

`-c 2` = send 2 pings and stop. On Linux ping runs forever without it.

### `traceroute`: where does the path stop?

```
$ traceroute -n 8.8.8.8
 1  10.0.5.1     0.45 ms  0.40 ms  0.39 ms
 2  10.0.0.1     1.10 ms  1.05 ms  1.02 ms
 3  * * *
 4  * * *
```

Each line is one router on the way. `* * *` = no answer from that hop. If every line after a point is `* * *`, the path breaks after the last hop that answered (here after 10.0.0.1).

### DNS: `cat /etc/resolv.conf` and `dig`

```
$ cat /etc/resolv.conf
nameserver 10.0.0.2

$ dig +short google.com
142.250.183.110

$ dig google.com
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 4521
;; ANSWER SECTION:
google.com.		300	IN	A	142.250.183.110
;; SERVER: 10.0.0.2#53(10.0.0.2)
```

| Part | Meaning |
|---|---|
| `nameserver 10.0.0.2` | The DNS server this machine uses |
| `status: NOERROR` + ANSWER | Name found |
| `status: NXDOMAIN` | Name does not exist |
| `status: SERVFAIL` | DNS server failed |
| `connection timed out; no servers could be reached` | Cannot reach the DNS server at all |
| `SERVER:` | Which DNS server answered |

Test with another DNS server: `dig @8.8.8.8 google.com`. If that works and the normal one does not, the configured DNS server is the problem.

### `curl -I`: does the website answer?

```
$ curl -I https://example.com
HTTP/2 200
content-type: text/html; charset=UTF-8
```

`-I` = only show the headers. The first line has the status code (200 OK, 404 not found, 500 / 502 / 504 server side errors). `Could not resolve host` = DNS. `Connection timed out` = blocked. `Connection refused` = nothing listening.

## 11. Capturing to a file and copying it

### Run a capture in the background

```
$ sudo nohup tcpdump -i any -nn -s 0 "port 5060 or portrange 10000-20000" -C 100 -W 10 -w /var/tmp/voip.pcap &
[1] 4821
nohup: ignoring input and appending output to 'nohup.out'
```

| Part | Meaning |
|---|---|
| `nohup` | Keep running even if my SSH session closes |
| `&` | Run in the background, give me the prompt back |
| `[1] 4821` | Job number 1, process ID 4821 |
| `-s 0` | Capture whole packets |
| `-C 100` | Start a new file every 100 MB |
| `-W 10` | Keep at most 10 files, then overwrite the oldest (about 1 GB in total) |
| `-w /var/tmp/voip.pcap` | Files are named `voip.pcap0`, `voip.pcap1` and so on |

### Check and stop it

```
$ pgrep -a tcpdump
4821 tcpdump -i any -nn -s 0 port 5060 or portrange 10000-20000 -C 100 -W 10 -w /var/tmp/voip.pcap

$ sudo kill 4821
```

`jobs` lists background jobs started in this same terminal. `pgrep -a` finds the process from any terminal.

### Read a saved capture

```
$ tcpdump -nn -r /var/tmp/voip.pcap0 | head -3
reading from file /var/tmp/voip.pcap0, link-type LINUX_SLL2 (Linux cooked v2), snapshot length 262144
10:20:01.000112 IP 10.0.5.20.5060 > 203.0.113.9.5060: SIP: INVITE sip:1001@203.0.113.9 SIP/2.0
10:20:01.040551 IP 203.0.113.9.5060 > 10.0.5.20.5060: SIP: SIP/2.0 100 Trying
```

Reading a file does not need sudo. You can add filters: `tcpdump -nn -r file.pcap port 5060`.

### Copy the file to another machine

```
$ scp /var/tmp/voip.pcap0 olivia@10.0.5.50:/home/olivia/
voip.pcap0                         100%  100MB  48.2MB/s   00:02

$ rsync -avz --progress /var/tmp/voip.pcap* olivia@10.0.5.50:/home/olivia/captures/
sending incremental file list
voip.pcap0
    104,857,600 100%   52.10MB/s    0:00:01
voip.pcap1
     38,201,344 100%   49.80MB/s    0:00:00
sent 41,903,211 bytes  received 54 bytes  16,761,306.00 bytes/sec
```

| Command | When |
|---|---|
| `scp file user@host:/path/` | Copy one or a few files once |
| `rsync -avz file user@host:/path/` | Copy many files or big folders. If it stops halfway, run it again and it only copies what is missing |
| `-a` | Keep permissions and times |
| `-v` | Show what is copied |
| `-z` | Compress while sending |

## Sources I learned from

| Source | Link |
|---|---|
| Opensource.com: An introduction to using tcpdump at the Linux command line | https://opensource.com/article/18/10/introduction-tcpdump |
| Comparitech: tcpdump cheat sheet | https://www.comparitech.com/net-admin/tcpdump-cheat-sheet/ |
| Packet Pushers: Masterclass, tcpdump, interpreting output | https://packetpushers.net/blog/masterclass-tcpdump-interpreting-output/ |
| tcpdump manual page (official) | https://www.man7.org/linux/man-pages/man1/tcpdump.1.html |
| Linux man pages: `ip`, `ping`, `scp`, `rsync` | https://man7.org/linux/man-pages/man8/ip.8.html, https://man7.org/linux/man-pages/man8/ping.8.html, https://man7.org/linux/man-pages/man1/scp.1.html, https://man7.org/linux/man-pages/man1/rsync.1.html |
