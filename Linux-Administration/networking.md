# 🌐 Linux Networking – Complete Commands & Troubleshooting Guide

![Linux](https://img.shields.io/badge/Linux-Networking-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![DevOps](https://img.shields.io/badge/DevOps-Engineer-blue?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Basic%20to%20Advanced-success?style=for-the-badge)
![Practice](https://img.shields.io/badge/Hands--On-25%20Tasks-orange?style=for-the-badge)

> **Complete Linux Networking Guide for Linux Administrators and DevOps Engineers**

---

## 📚 Table of Contents

1. [Introduction](#-1-introduction)
2. [Network Interface Information](#-2-network-interface-information)
3. [IP Address Configuration](#-3-ip-address-configuration)
4. [Network Connectivity Testing](#-4-network-connectivity-testing)
5. [DNS Commands](#-5-dns-domain-name-system-commands)
6. [Port and Socket Management](#-6-port--socket-management)
7. [Routing Management](#-7-routing-management)
8. [Firewall Management](#-8-firewall-management)
9. [HTTP and Download Testing](#-9-network-download--http-testing)
10. [Packet Capture and Analysis](#-10-network-packet-capture--analysis)
11. [Network Performance](#-11-network-interface-statistics--performance)
12. [SSH and Remote Connectivity](#-12-ssh--remote-connectivity)
13. [NetworkManager Configuration](#-13-network-configuration--networkmanager)
14. [Troubleshooting Commands](#-14-network-troubleshooting--diagnostics)
15. [Networking Configuration Files](#-15-important-networking-configuration-files)
16. [Real-Time DevOps Scenarios](#-16-real-time-devops-networking-scenarios)
17. [Hands-on Practice – 25 Tasks](#-17-hands-on-linux-networking-practice)
18. [Top 20 Interview Commands](#-18-top-20-must-know-networking-commands)
19. [Useful Networking Concepts](#-19-important-networking-concepts)
20. [Quick Revision](#-20-quick-revision)

---

## 🎯 1. Introduction

Linux Networking ante servers madhya communication, IP address configuration, DNS resolution, port connectivity, routing, firewall management, packet analysis, and network troubleshooting lantivi manage cheyadam.

### Why do we need Linux Networking?

- 🌐 Server-to-server communication.
- 🔍 IP address and network interface management.
- 🔗 Application port connectivity.
- 📡 DNS resolution.
- 🔐 Firewall and network security.
- 📦 HTTP/HTTPS API testing.
- 🚀 Network performance monitoring.
- 🛠️ Production network troubleshooting.

### Basic Networking Flow

```text
             Client
                |
                v
          DNS Resolution
                |
                v
          IP Address
                |
                v
          Routing Table
                |
                v
           Firewall
                |
                v
          Server IP:Port
                |
                v
           Application
                |
                v
             Response
```

---

## 🔌 2. Network Interface Information

Network interfaces and their status check cheyadaniki.

| No. | Command | Purpose |
|---|---|---|
| 1 | `ip addr` | Display IP addresses |
| 2 | `ip a` | Short form of IP address |
| 3 | `ip link` | Display network interfaces |
| 4 | `ip link show` | Interface status |
| 5 | `ip link show up` | Active interfaces |
| 6 | `ip -s link` | Network RX/TX statistics |
| 7 | `ifconfig` | Display network configuration |
| 8 | `ifconfig -a` | Show all interfaces |
| 9 | `ip addr show eth0` | Specific interface IP |
| 10 | `hostname -I` | Display server IP addresses |
| 11 | `nmcli device status` | Network device status |
| 12 | `ethtool eth0` | Ethernet interface information |

### Practical Examples

```bash
# Display all network interfaces
ip addr

# Display interfaces in brief format
ip -br addr

# Display interface status
ip link show

# Display only active interfaces
ip link show up

# Check a specific interface
ip addr show eth0

# Display RX and TX statistics
ip -s link

# Display server IP addresses
hostname -I

# Check NetworkManager devices
nmcli device status
```

**Important:**

- `ip` is the modern replacement for many `ifconfig` use cases.
- `ifconfig` may require the `net-tools` package.
- `ethtool` may require installation.
- Interface names can be `eth0`, `ens33`, `enp0s3`, etc. Do not assume every server uses `eth0`.

---

## 🌍 3. IP Address Configuration

IP addresses ni view and configure cheyadaniki.

| No. | Command | Purpose |
|---|---|---|
| 1 | `ip addr` | View IP addresses |
| 2 | `ip addr show eth0` | View specific interface IP |
| 3 | `ip addr add 192.168.1.100/24 dev eth0` | Add IP address |
| 4 | `ip addr del 192.168.1.100/24 dev eth0` | Remove IP address |
| 5 | `ip link set eth0 up` | Enable interface |
| 6 | `ip link set eth0 down` | Disable interface |
| 7 | `ip -4 addr` | IPv4 addresses |
| 8 | `ip -6 addr` | IPv6 addresses |
| 9 | `ip -br addr` | Brief IP information |

### Practical Examples

```bash
# Check IPv4 addresses
ip -4 addr

# Check IPv6 addresses
ip -6 addr

# Add an IP address temporarily
sudo ip addr add 192.168.1.100/24 dev eth0

# Remove an IP address
sudo ip addr del 192.168.1.100/24 dev eth0

# Enable interface
sudo ip link set eth0 up

# Disable interface
sudo ip link set eth0 down
```

> ⚠️ **Warning:** IP changes can disconnect your SSH session. The `ip addr add` and `ip addr del` commands generally modify runtime configuration and may not survive a reboot. Practice only on a test VM or with console access.

---

## 📡 4. Network Connectivity Testing

Server connectivity check cheyadaniki.

| No. | Command | Purpose |
|---|---|---|
| 1 | `ping google.com` | Check connectivity |
| 2 | `ping -c 4 google.com` | Send 4 packets |
| 3 | `ping 8.8.8.8` | Test IP connectivity |
| 4 | `ping -i 2 google.com` | Send packets every 2 seconds |
| 5 | `traceroute google.com` | Trace network path |
| 6 | `tracepath google.com` | Trace path and MTU |
| 7 | `mtr google.com` | Continuous route diagnostics |
| 8 | `curl -I https://google.com` | Check HTTP response headers |
| 9 | `curl -v https://google.com` | Detailed connection information |
| 10 | `wget https://example.com` | Test HTTP download |
| 11 | `nc -zv server 443` | Test TCP port connectivity |

### Practical Examples

```bash
# Test internet connectivity using IP
ping -c 4 8.8.8.8

# Test domain connectivity
ping -c 4 google.com

# Check network path
traceroute google.com

# Alternative route tracing
tracepath google.com

# Continuous route diagnostics
mtr google.com

# Check HTTPS response
curl -I https://google.com

# Test port connectivity
nc -zv google.com 443
```

### Understanding Connectivity Results

| Result | Meaning |
|---|---|
| `64 bytes from...` | ICMP reply received |
| `Destination Host Unreachable` | Destination cannot be reached through the current network path |
| `Request timed out` | No response within the timeout |
| `Name or service not known` | Hostname resolution failed |
| `Network is unreachable` | No usable route to destination |

> 💡 **Interview Tip:** If `ping 8.8.8.8` works but `ping google.com` fails, investigate DNS resolution first.

**Note:** A failed ping does not always mean the server is down. ICMP traffic may be blocked by a firewall.

---

## 🔎 5. DNS (Domain Name System) Commands

DNS domain names ni IP addresses ki resolve chesthundi.

| No. | Command | Purpose |
|---|---|---|
| 1 | `nslookup google.com` | DNS lookup |
| 2 | `dig google.com` | Detailed DNS query |
| 3 | `dig +short google.com` | Only DNS answer |
| 4 | `dig google.com MX` | Check mail records |
| 5 | `dig google.com NS` | Check name servers |
| 6 | `dig google.com A` | IPv4 record |
| 7 | `dig google.com AAAA` | IPv6 record |
| 8 | `host google.com` | DNS lookup |
| 9 | `getent hosts google.com` | Resolve hostname using system lookup configuration |
| 10 | `cat /etc/resolv.conf` | DNS resolver configuration |
| 11 | `cat /etc/hosts` | Local hostname mapping |
| 12 | `resolvectl status` | DNS configuration status |

### Practical Examples

```bash
# DNS lookup
nslookup google.com

# Detailed DNS lookup
dig google.com

# Display only IP addresses
dig +short google.com

# Check IPv4 record
dig google.com A

# Check IPv6 record
dig google.com AAAA

# Check mail records
dig google.com MX

# Check name servers
dig google.com NS

# Resolve using system name service configuration
getent hosts google.com

# Check DNS resolver
cat /etc/resolv.conf

# Check local hostname mapping
cat /etc/hosts

# Check systemd-resolved status
resolvectl status
```

### Common DNS Record Types

| Record | Purpose |
|---|---|
| A | Maps domain to IPv4 address |
| AAAA | Maps domain to IPv6 address |
| CNAME | Alias of another domain |
| MX | Mail server record |
| NS | Name server record |
| TXT | Text information, verification, SPF, etc. |
| PTR | Reverse DNS lookup |
| SOA | Zone authority information |

### DNS Troubleshooting Flow

```text
Domain not resolving
        |
        v
Check /etc/resolv.conf
        |
        v
Run nslookup domain
        |
        v
Run dig domain
        |
        v
Check DNS server response
        |
        v
Check /etc/hosts
        |
        v
Check system resolver configuration
```

---

## 🚪 6. Port & Socket Management

Open ports and listening services check cheyadaniki.

| No. | Command | Purpose |
|---|---|---|
| 1 | `ss -tuln` | Listening TCP/UDP ports |
| 2 | `ss -tulnp` | Ports with process information |
| 3 | `ss -tan` | TCP sockets |
| 4 | `ss -uan` | UDP sockets |
| 5 | `ss -s` | Socket statistics |
| 6 | `ss -lntp` | Listening TCP ports |
| 7 | `netstat -tulnp` | Network connections |
| 8 | `lsof -i` | Network files and connections |
| 9 | `lsof -i :8080` | Check port 8080 |
| 10 | `nc -zv localhost 8080` | Test local port connectivity |
| 11 | `fuser -n tcp 8080` | Find process using TCP port |

### Understanding ss Options

| Option | Meaning |
|---|---|
| `-t` | TCP |
| `-u` | UDP |
| `-l` | Listening sockets |
| `-n` | Numeric addresses and ports |
| `-p` | Process information |
| `-a` | All sockets |

### Practical Examples

```bash
# Display listening TCP and UDP ports
sudo ss -tulnp

# Display listening TCP ports
sudo ss -lntp

# Check TCP connections
ss -tan

# Check UDP sockets
ss -uan

# Display socket statistics
ss -s

# Find process using port 8080
sudo lsof -i :8080

# Test port connectivity
nc -zv localhost 8080

# Find process using TCP port 8080
sudo fuser -n tcp 8080
```

### Common Application Ports

| Port | Service |
|---|---|
| 22 | SSH |
| 25 | SMTP |
| 53 | DNS |
| 80 | HTTP |
| 110 | POP3 |
| 143 | IMAP |
| 443 | HTTPS |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 6379 | Redis |
| 8080 | Common application / HTTP alternate |
| 9090 | Common monitoring/application port |
| 3000 | Common development application port |

> 💡 **Important:** A port appearing in `ss -tuln` means a local socket is listening. It does not guarantee that remote clients can reach it. Check firewall rules, routing, and application binding address too.

---

## 🛣️ 7. Routing Management

Network traffic ekkada ki vellalo routing information decide chesthundi.

| No. | Command | Purpose |
|---|---|---|
| 1 | `ip route` | Display routing table |
| 2 | `ip route show` | Show all routes |
| 3 | `ip route get 8.8.8.8` | Find route to destination |
| 4 | `ip route show default` | Display default route |
| 5 | `route -n` | Display routing table |
| 6 | `ip neigh` | Neighbor/ARP table |
| 7 | `arp -a` | Display ARP entries |
| 8 | `ip route add` | Add route |
| 9 | `ip route del` | Delete route |

### Practical Examples

```bash
# Display routing table
ip route

# Display default gateway
ip route show default

# Find route to a destination
ip route get 8.8.8.8

# Display neighbor table
ip neigh

# Display ARP entries (if net-tools is installed)
arp -a
```

### Add and Delete Routes

```bash
# Add a route (example network)
sudo ip route add 192.168.2.0/24 via 192.168.1.1

# Delete the route
sudo ip route del 192.168.2.0/24
```

> ⚠️ Route modifications can interrupt server connectivity. Verify gateway and interface details before changing production routes.

---

## 🔥 8. Firewall Management

Linux server firewall rules manage cheyadaniki.

| No. | Command | Purpose |
|---|---|---|
| 1 | `ufw status` | Check UFW status |
| 2 | `ufw status verbose` | Detailed firewall status |
| 3 | `ufw enable` | Enable UFW |
| 4 | `ufw disable` | Disable UFW |
| 5 | `ufw allow 80/tcp` | Allow HTTP port |
| 6 | `ufw allow 443/tcp` | Allow HTTPS port |
| 7 | `ufw deny 8080/tcp` | Deny port 8080 |
| 8 | `firewall-cmd --state` | Check firewalld status |
| 9 | `firewall-cmd --list-all` | List firewall rules |
| 10 | `firewall-cmd --list-ports` | List allowed ports |
| 11 | `iptables -L -n -v` | Display iptables rules |
| 12 | `nft list ruleset` | Display nftables rules |

### UFW Practical Examples

```bash
# Check firewall status
sudo ufw status verbose

# Allow SSH before enabling UFW on a remote server
sudo ufw allow 22/tcp

# Allow HTTP
sudo ufw allow 80/tcp

# Allow HTTPS
sudo ufw allow 443/tcp

# Allow application port
sudo ufw allow 8080/tcp

# Deny application port
sudo ufw deny 8080/tcp
```

### Firewalld Examples

```bash
# Check firewalld status
sudo firewall-cmd --state

# Display all active rules
sudo firewall-cmd --list-all

# Display allowed ports
sudo firewall-cmd --list-ports

# Add HTTP permanently
sudo firewall-cmd --permanent --add-service=http

# Apply permanent changes
sudo firewall-cmd --reload
```

### iptables and nftables

```bash
# List iptables rules
sudo iptables -L -n -v

# List nftables ruleset
sudo nft list ruleset
```

> 🚨 **Production Safety:** Never blindly disable a firewall or flush firewall rules. Confirm the active firewall technology, preserve SSH access, and use an approved change plan. Firewall tools may coexist or use different backends.

---

## 🌐 9. Network Download & HTTP Testing

HTTP/HTTPS requests test cheyadaniki.

| No. | Command | Purpose |
|---|---|---|
| 1 | `curl https://example.com` | Fetch website content |
| 2 | `curl -I https://example.com` | Check response headers |
| 3 | `curl -v https://example.com` | Verbose connection |
| 4 | `curl -o output.html URL` | Save response to file |
| 5 | `curl -L URL` | Follow redirects |
| 6 | `curl -X GET URL` | Send GET request |
| 7 | `curl -X POST URL` | Send POST request |
| 8 | `curl -w "%{http_code}" URL` | Display HTTP status code |
| 9 | `wget URL` | Download file |
| 10 | `wget -O file.txt URL` | Save with custom filename |

### Practical Examples

```bash
# Fetch website content
curl https://example.com

# Display response headers
curl -I https://example.com

# Verbose connection troubleshooting
curl -v https://example.com

# Follow redirects
curl -L https://example.com

# Save output to a file
curl -o output.html https://example.com

# Check HTTP status code
curl -s -o /dev/null -w "%{http_code}\n" https://example.com

# Test API GET request
curl -X GET https://api.example.com/health

# Test API POST request
curl -X POST https://api.example.com/data \
  -H "Content-Type: application/json" \
  -d '{"name":"linux"}'

# Download a file
wget https://example.com/file.zip

# Save using custom filename
wget -O output.zip https://example.com/file.zip
```

### HTTP Status Codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 301 | Moved Permanently |
| 302 | Found / Redirect |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

---

## 📦 10. Network Packet Capture & Analysis

Network packets ni capture and analyze cheyadaniki.

| No. | Command | Purpose |
|---|---|---|
| 1 | `tcpdump -D` | List capture interfaces |
| 2 | `tcpdump -i eth0` | Capture packets |
| 3 | `tcpdump -i any` | Capture on all interfaces |
| 4 | `tcpdump -n` | Disable name resolution |
| 5 | `tcpdump port 80` | Capture port 80 traffic |
| 6 | `tcpdump port 443` | Capture port 443 traffic |
| 7 | `tcpdump host 192.168.1.10` | Capture traffic for host |
| 8 | `tcpdump -w capture.pcap` | Save packet capture |
| 9 | `tcpdump -r capture.pcap` | Read saved capture |
| 10 | `tshark` | Command-line packet analysis |
| 11 | `wireshark` | Graphical packet analysis |

### Practical Examples

```bash
# List capture interfaces
sudo tcpdump -D

# Capture packets on all interfaces
sudo tcpdump -i any

# Capture packets without DNS resolution
sudo tcpdump -i any -n

# Capture HTTP traffic
sudo tcpdump -i any -n port 80

# Capture HTTPS traffic
sudo tcpdump -i any -n port 443

# Capture traffic for a specific host
sudo tcpdump -i any host 192.168.1.10

# Capture traffic and save to file
sudo tcpdump -i any -w capture.pcap

# Read saved packet capture
tcpdump -r capture.pcap
```

> 🔐 **Security Note:** Packet captures can contain sensitive metadata and sometimes application data. Capture only authorized traffic, protect the files, and avoid exposing credentials or personal information.

---

## 📊 11. Network Interface Statistics & Performance

Network traffic and interface performance check cheyadaniki.

| No. | Command | Purpose |
|---|---|---|
| 1 | `ip -s link` | RX/TX statistics |
| 2 | `sar -n DEV 1 5` | Network device statistics |
| 3 | `sar -n TCP 1 5` | TCP statistics |
| 4 | `sar -n EDEV 1 5` | Network error statistics |
| 5 | `iftop` | Live bandwidth by connections |
| 6 | `nload` | Live network traffic |
| 7 | `vnstat` | Network traffic history |
| 8 | `ethtool eth0` | Interface speed and duplex |
| 9 | `ethtool -S eth0` | Interface-level statistics |
| 10 | `iperf3` | Network throughput testing |

### Practical Examples

```bash
# RX/TX statistics
ip -s link

# Network device statistics
sar -n DEV 1 5

# TCP statistics
sar -n TCP 1 5

# Network error statistics
sar -n EDEV 1 5

# Interface speed and duplex
sudo ethtool eth0

# Interface detailed statistics
sudo ethtool -S eth0

# Network bandwidth testing
iperf3 --version
```

### Important Performance Metrics

| Metric | Meaning |
|---|---|
| RX | Received traffic |
| TX | Transmitted traffic |
| RX errors | Receive-side errors |
| TX errors | Transmit-side errors |
| Dropped packets | Packets discarded |
| Packet loss | Packets not reaching destination |
| Latency | Time taken for data to travel |
| Throughput | Actual data transferred per second |
| Bandwidth | Maximum data transfer capacity |

---

## 🔐 12. SSH & Remote Connectivity

Remote Linux servers ki securely connect avvadaniki.

| No. | Command | Purpose |
|---|---|---|
| 1 | `ssh user@server-ip` | Connect remote server |
| 2 | `ssh -p 2222 user@server-ip` | Connect using custom port |
| 3 | `ssh -i key.pem user@server-ip` | Connect using private key |
| 4 | `scp file.txt user@server:/tmp/` | Copy file to remote server |
| 5 | `scp user@server:/tmp/file.txt .` | Copy file from remote |
| 6 | `sftp user@server-ip` | Secure file transfer |
| 7 | `ssh -v user@server-ip` | Debug SSH connection |
| 8 | `ssh-keygen` | Generate SSH key pair |
| 9 | `ssh-copy-id user@server-ip` | Copy public key to server |
| 10 | `nc -zv server-ip 22` | Test SSH port |

### Practical Examples

```bash
# Connect to remote server
ssh ubuntu@192.168.1.100

# Connect using custom SSH port
ssh -p 2222 ubuntu@192.168.1.100

# Connect using private key
ssh -i key.pem ubuntu@192.168.1.100

# Copy local file to remote server
scp file.txt ubuntu@192.168.1.100:/tmp/

# Copy remote file to local machine
scp ubuntu@192.168.1.100:/tmp/file.txt .

# Generate SSH key pair
ssh-keygen

# Copy public key to remote server
ssh-copy-id ubuntu@192.168.1.100

# Debug SSH connection
ssh -v ubuntu@192.168.1.100

# Test SSH port
nc -zv 192.168.1.100 22
```

---

## ⚙️ 13. Network Configuration & NetworkManager

Network configuration manage cheyadaniki.

| No. | Command | Purpose |
|---|---|---|
| 1 | `nmcli device status` | Device status |
| 2 | `nmcli connection show` | List connections |
| 3 | `nmcli connection show --active` | Active connections |
| 4 | `nmcli device show` | Device configuration |
| 5 | `nmcli general status` | NetworkManager status |
| 6 | `systemctl status NetworkManager` | Check service status |
| 7 | `networkctl status` | Check systemd-networkd status |
| 8 | `cat /etc/netplan/*.yaml` | View Netplan configuration |
| 9 | `netplan get` | Display Netplan configuration |

### Practical Examples

```bash
# Check device status
nmcli device status

# List connections
nmcli connection show

# Display active connections
nmcli connection show --active

# Display device configuration
nmcli device show

# NetworkManager service status
systemctl status NetworkManager

# systemd-networkd status
networkctl status

# View Netplan configuration
cat /etc/netplan/*.yaml

# Display merged Netplan configuration
sudo netplan get
```

> 💡 Ubuntu servers may use Netplan with NetworkManager or systemd-networkd as the renderer. Identify the active networking service before making configuration changes.

---

## 🛠️ 14. Network Troubleshooting & Diagnostics

| Scenario | Command |
|---|---|
| Check server IP | `ip addr` |
| Check default gateway | `ip route` |
| Check DNS resolution | `nslookup google.com` |
| Check DNS records | `dig google.com` |
| Check internet connectivity | `ping -c 4 8.8.8.8` |
| Check domain connectivity | `ping -c 4 google.com` |
| Check network path | `traceroute google.com` |
| Check open ports | `sudo ss -tulnp` |
| Check port 8080 | `nc -zv localhost 8080` |
| Check HTTP response | `curl -I http://localhost` |
| Check interface errors | `ip -s link` |
| Check listening application | `sudo lsof -i :8080` |
| Check DNS resolver | `cat /etc/resolv.conf` |
| Check routing issue | `ip route get 8.8.8.8` |
| Capture network packets | `sudo tcpdump -i any -n` |

### Production Troubleshooting Workflow

```text
Application not reachable
          |
          v
Check server IP
          |
          v
Check network interface
          |
          v
Check default gateway
          |
          v
Check DNS resolution
          |
          v
Check destination port
          |
          v
Check application listening status
          |
          v
Check firewall rules
          |
          v
Test using curl / nc
          |
          v
Capture packets if required
          |
          v
Identify root cause and resolve
```

---

## 📁 15. Important Networking Configuration Files

| File | Purpose |
|---|---|
| `/etc/hosts` | Local hostname-to-IP mapping |
| `/etc/resolv.conf` | DNS resolver configuration |
| `/etc/hostname` | System hostname |
| `/etc/ssh/sshd_config` | SSH server configuration |
| `/etc/nsswitch.conf` | Name service lookup configuration |
| `/etc/netplan/` | Netplan network configuration |
| `/etc/NetworkManager/` | NetworkManager configuration |
| `/etc/services` | Well-known service port mappings |
| `/proc/net/` | Kernel network information |

### Useful Commands

```bash
# Local hostname mappings
cat /etc/hosts

# DNS resolver configuration
cat /etc/resolv.conf

# Hostname
cat /etc/hostname

# Name service configuration
cat /etc/nsswitch.conf

# SSH server configuration
sudo cat /etc/ssh/sshd_config

# Network services and port mappings
cat /etc/services

# Kernel network information
ls /proc/net/
```

---

## 🚨 16. Real-Time DevOps Networking Scenarios

Practice these scenarios like real production support tickets.

| No. | Production Issue | Investigation Focus |
|---|---|---|
| 1 | Linux server internet connectivity ledu | IP, route, DNS, firewall |
| 2 | Server IP wrong ga configure ayyindi | `ip addr`, Netplan |
| 3 | DNS resolution fail avuthondi | `dig`, `nslookup` |
| 4 | Application port 8080 listen avvatledu | `ss`, `lsof`, service logs |
| 5 | Nginx port 80 lo listen avvatledu | Nginx status, config, logs |
| 6 | Server-to-server communication fail | Routing, firewall, connectivity |
| 7 | SSH connection timeout | Port 22, firewall, SSH service |
| 8 | Application API returns HTTP 502 | Upstream connectivity, proxy logs |
| 9 | Application API returns HTTP 504 | Upstream response time, timeout |
| 10 | Server lo high network traffic undi | `iftop`, `nload`, `sar` |
| 11 | Packet drops and interface errors | `ip -s link`, `ethtool -S` |
| 12 | Default gateway unreachable | `ip route`, `ip neigh` |
| 13 | Firewall application port ni block chesthondi | UFW, firewalld, nftables |
| 14 | DNS correct IP return cheyyatledu | DNS records, resolver, cache |
| 15 | Network latency ekkuvaga undi | `ping`, `mtr`, `traceroute` |

### Example: Application Port 8080 Not Working

**Step 1: Check application process**

```bash
pgrep -a java
```

**Step 2: Check listening port**

```bash
sudo ss -lntp | grep ':8080'
```

**Step 3: Check local connectivity**

```bash
nc -zv localhost 8080
```

**Step 4: Check HTTP response**

```bash
curl -v http://localhost:8080
```

**Step 5: Check firewall**

```bash
sudo ufw status verbose
```

**Step 6: Check application logs**

```bash
sudo journalctl -u nginx -n 100 --no-pager
```

Replace `nginx` with the actual application service name.

**Step 7: Verify listening address**

- `127.0.0.1:8080` – Listens only on loopback.
- `0.0.0.0:8080` – Listens on all IPv4 interfaces.
- `[::]:8080` – IPv6 wildcard listener; IPv4 behavior depends on system configuration.

---

## 🧪 17. Hands-on Linux Networking Practice

<details>
<summary><strong>📋 Click to view 25 practical tasks</strong></summary>

### Network Interface & IP

- [ ] 1. Check IP address using `ip addr`.
- [ ] 2. List all network interfaces.
- [ ] 3. Check interface status.
- [ ] 4. Check default gateway.
- [ ] 5. Check DNS resolver configuration.

### Connectivity & DNS

- [ ] 6. Ping `8.8.8.8`.
- [ ] 7. Ping `google.com`.
- [ ] 8. Resolve domain using `nslookup`.
- [ ] 9. Check DNS using `dig`.
- [ ] 10. Display routing table.

### Ports & HTTP

- [ ] 11. Display listening TCP/UDP ports.
- [ ] 12. Find process using port 8080.
- [ ] 13. Test port 443 using `nc`.
- [ ] 14. Check HTTP response using `curl`.
- [ ] 15. Trace network path using `traceroute`.

### Advanced Networking

- [ ] 16. Check network interface statistics.
- [ ] 17. Display ARP/neighbor table.
- [ ] 18. Check SSH service status.
- [ ] 19. Check firewall rules.
- [ ] 20. Capture packets using `tcpdump`.

### DevOps Troubleshooting

- [ ] 21. Check network device status using `nmcli`.
- [ ] 22. Check network errors using `sar`.
- [ ] 23. Test API endpoint using `curl`.
- [ ] 24. Check application connectivity between two servers.
- [ ] 25. Troubleshoot a simulated DNS failure.

</details>

### Practice Environment

Use your Ubuntu VM or a Linux test server. For commands that change IPs, routes, firewall rules, or SSH settings, use a disposable lab environment.

---

## 🎯 18. Top 20 Must-Know Networking Commands for Interviews

| No. | Command | Purpose |
|---|---|---|
| 1 | `ip addr` | IP address |
| 2 | `ip link` | Network interfaces |
| 3 | `ip route` | Routing table |
| 4 | `ip -s link` | Interface statistics |
| 5 | `ping` | Connectivity |
| 6 | `traceroute` | Network path |
| 7 | `tracepath` | Path and MTU |
| 8 | `nslookup` | DNS lookup |
| 9 | `dig` | Detailed DNS lookup |
| 10 | `host` | DNS lookup |
| 11 | `ss -tulnp` | Listening ports |
| 12 | `netstat -tulnp` | Network connections |
| 13 | `curl` | HTTP/API testing |
| 14 | `wget` | File download |
| 15 | `nc` | Port connectivity |
| 16 | `tcpdump` | Packet capture |
| 17 | `lsof -i` | Network connections |
| 18 | `iptables -L` | Firewall rules |
| 19 | `firewall-cmd --list-all` | Firewalld rules |
| 20 | `ssh` | Remote connectivity |

---

## 🧠 19. Important Networking Concepts

| Concept | Explanation |
|---|---|
| IP Address | Identifies a device on an IP network |
| Subnet Mask | Defines the network and host portions of an IPv4 address |
| Default Gateway | Router used for destinations outside the local network |
| DNS | Resolves domain names to IP addresses |
| DHCP | Automatically assigns network configuration |
| MAC Address | Link-layer hardware address |
| Port | Identifies an application endpoint |
| TCP | Connection-oriented transport protocol |
| UDP | Connectionless transport protocol |
| Routing | Selects a path for network traffic |
| Firewall | Controls allowed and denied network traffic |
| NAT | Translates network addresses |
| VPN | Creates an encrypted network tunnel |
| MTU | Maximum packet size supported by a network link |
| Latency | Time taken for data to travel |
| Packet Loss | Network packets that fail to reach their destination |

### TCP vs UDP

| TCP | UDP |
|---|---|
| Connection-oriented | Connectionless |
| Reliable delivery | No delivery guarantee |
| Ordered data delivery | No ordering guarantee |
| Acknowledgments | No built-in acknowledgments |
| Used by HTTP/HTTPS over TCP, SSH | Used by DNS commonly, streaming and other services |

---

## ⚡ 20. Quick Revision

### Network Interface

```bash
ip addr
ip link
ip -br addr
ip -s link
hostname -I
```

### IP and Routing

```bash
ip -4 addr
ip -6 addr
ip route
ip route get 8.8.8.8
ip neigh
```

### Connectivity

```bash
ping -c 4 8.8.8.8
ping -c 4 google.com
traceroute google.com
tracepath google.com
mtr google.com
```

### DNS

```bash
nslookup google.com
dig google.com
dig +short google.com
host google.com
getent hosts google.com
```

### Ports

```bash
sudo ss -tulnp
sudo ss -lntp
sudo lsof -i :8080
nc -zv localhost 8080
```

### HTTP / API

```bash
curl -I https://example.com
curl -v https://example.com
curl -s -o /dev/null -w "%{http_code}\n" https://example.com
wget https://example.com
```

### Firewall

```bash
sudo ufw status
sudo firewall-cmd --list-all
sudo iptables -L -n -v
sudo nft list ruleset
```

### Packet Capture

```bash
sudo tcpdump -D
sudo tcpdump -i any -n
sudo tcpdump -i any -n port 443
```

---

## 🏆 My Networking Learning Roadmap

Follow this learning order:

1. IP address and network interfaces.
2. Ping and connectivity.
3. DNS resolution.
4. Ports and sockets.
5. Routing and gateways.
6. Firewall management.
7. SSH and remote connectivity.
8. Curl and API troubleshooting.
9. Tcpdump and packet analysis.
10. Real-time DevOps networking troubleshooting.

### ⭐ Final Recommendation

First master these commands:

`ip addr` · `ip route` · `ping` · `nslookup` · `dig` · `ss` · `curl` · `nc` · `tcpdump` · `ssh`

Ee commands meeda strong knowledge unte production Linux networking troubleshooting start cheyochu.

---

## 📂 Suggested GitHub Repository Structure

```text
Linux-Administration/
│
├── 01-Directory-Management/
├── 02-File-Management/
├── 03-File-Viewing/
├── 04-Directory-Viewing-Searching/
├── 05-File-Searching/
├── 06-File-and-Directory-Permissions/
├── 07-System-Information/
├── 08-Process-Management/
│
├── 09-Networking/
│   └── Linux-Networking-Commands.md
│
└── README.md
```

### 📌 Suggested Commit Message

```bash
git add .
git commit -m "Add complete Linux networking commands and troubleshooting guide"
git push
```

**Keep Practicing. Keep Troubleshooting. Become a Better DevOps Engineer! 🚀**

