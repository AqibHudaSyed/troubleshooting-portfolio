# Interview Answers: Network and tcpdump

Interview questions from this topic and how I answer them. For the general method (question types, how to speak the 5 questions, security incident order) see [interview-answers.md](../interview-answers.md).

## 1. "A server can't reach the internet"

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

## 2. "RST vs no reply in tcpdump"

Type: difference between two things. One line for each, then what I check for each.

> "RST means my packet reached the server, but nothing is listening on that port. I check on the server with `ss -tlnp` and `systemctl status <service>`.
> No reply, meaning the SYN is sent again and again, means the packet is dropped on the way. I check the firewall, Security Group, NACL, routing, and if the server is up. If I can capture on the server too and see nothing, the packet never reached it."
