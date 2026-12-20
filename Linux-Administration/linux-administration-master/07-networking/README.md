# Networking

> GitHub-ready command and real-time practice reference.

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| IP addressing | Inspect IP addresses | `ip addr, hostname -I` | Confirm server private IP during connectivity checks. |
| Network interfaces | Inspect interface state | `ip link` | Check whether a network interface is up or down. |
| Routing | Inspect routes | `ip route` | Investigate why a server cannot reach another subnet. |
| DNS | Resolve hostnames | `dig, nslookup, getent hosts, resolvectl` | Check whether an application hostname resolves correctly. |
| Connectivity | Test reachability | `ping, tracepath, traceroute` | Test network reachability and investigate path issues where permitted. |
| Port connectivity | Test TCP port | `nc -vz, telnet` | Verify whether an application or database port is reachable. |
| HTTP testing | Send HTTP requests | `curl, wget` | Test a health endpoint and inspect response headers. |
| Listening ports | Inspect listening sockets | `ss -tulnp, lsof -i` | Identify which process listens on port 8080. |
| Firewall | Inspect host firewall | `ufw, firewall-cmd, nft` | Check whether host firewall allows an approved application port. |
| SSH | Secure remote login | `ssh, ssh-keygen, ssh-copy-id` | Connect to a Linux server using approved key authentication. |
| File transfer | Copy files securely | `scp, sftp, rsync` | Transfer deployment artifacts to a remote server. |
| Packet capture | Capture network traffic | `tcpdump` | Capture traffic in a lab to investigate connection failures. |
| Network statistics | Inspect interface and socket stats | `ip -s link, ss -s, sar -n` | Investigate interface errors, socket counts or utilization. |

## Lab record
- Date:
- Linux distribution/version:
- Lab environment:
- Commands practised:
- Expected result:
- Actual result:
- Troubleshooting notes:
- Evidence/screenshot:

## Safety
Practise destructive operations only on disposable VM disks and test accounts. Review command manuals and verify target paths/devices before changes.
