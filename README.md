# Raspberry Pi Network Services Homelab

**Pi-hole | WireGuard | DuckDNS | Docker | Uptime Kuma | Netdata**

## Project Overview

This homelab project focuses on deploying and managing network services using a Raspberry Pi 4. The objective was to gain hands-on experience with Linux system administration, DNS filtering, VPN connectivity, network configuration, and infrastructure monitoring.

The Raspberry Pi hosts **Pi-hole** for DNS-based advertisement and tracker blocking, **WireGuard** for encrypted remote access, and **DuckDNS** for dynamic DNS updates. Additionally, **Uptime Kuma** and **Netdata** provide visibility into service availability and system performance.

Throughout the deployment, I configured static IPv4 addressing, implemented UDP port forwarding, managed Linux routing and NAT rules, and troubleshot connectivity issues involving DNS resolution, VPN handshakes, and network interface selection.

### Hardware & Software

| Component | Description |
|---|---|
| Raspberry Pi 4 | 4 GB RAM, 32 GB microSD card |
| Operating System | Raspberry Pi OS |
| Gateway | Xfinity Gateway |
| Ethernet Switch | TP-Link TL-SG108E |
| DNS Filtering | Pi-hole |
| VPN Server | WireGuard / PiVPN |
| Dynamic DNS | DuckDNS |
| Containerization | Docker |
| Uptime Monitoring | Uptime Kuma |
| Performance Monitoring | Netdata |
| Remote Administration | SSH |

### Project Objectives

- Deploy and administer a Linux-based network services host.
- Implement DNS-based advertisement and tracker filtering for configured clients.
- Establish encrypted remote connectivity using WireGuard.
- Configure dynamic DNS to accommodate changes in the public IP address.
- Monitor system performance and service availability.
- Develop practical troubleshooting experience with routing, NAT, DNS, and VPN connectivity.

---

## 1. Infrastructure & Network Configuration

I deployed Raspberry Pi OS on a Raspberry Pi 4 and configured **headless administration through SSH**, allowing remote management from Windows PowerShell without requiring a dedicated monitor or keyboard.

The Raspberry Pi operates on a private `10.0.0.0/24` LAN behind an Xfinity gateway. The network includes a TP-Link TL-SG108E Gigabit Ethernet switch connecting wired devices to the gateway.

The Raspberry Pi uses separate Ethernet and Wi-Fi interfaces, allowing it to maintain distinct addresses for network connectivity and remote administration.

### Network Addressing

| Component | Configuration |
|---|---|
| Default Gateway | `10.0.0.1` |
| LAN Subnet | `10.0.0.0/24` |
| Management IP | `10.0.0.50` |
| Ethernet IP | `10.0.0.88` |
| WireGuard VPN Subnet | `10.106.142.0/24` |
| WireGuard Server IP | `10.106.142.1` |
| Management Protocol | SSH (TCP 22) |

### Static IPv4 Configuration

To ensure consistent addressing for DNS, VPN, and administrative access, I configured static IPv4 addressing using NetworkManager.

The Ethernet connection was configured with the following command:

```bash
sudo nmcli connection modify "netplan-eth0" \
  ipv4.addresses "10.0.0.88/24" \
  ipv4.gateway "10.0.0.1" \
  ipv4.method manual
```

The configuration establishes a predictable Ethernet IPv4 address and gateway. With `eth0` assigned a lower route metric than Wi-Fi, Ethernet is the preferred default route.

### Configuration Verification

I used the following Linux networking commands to inspect interface addressing, verify routing, and test connectivity to the default gateway:

```bash
ip -br addr
ip route
ping -c 4 10.0.0.1
```

These checks were used to confirm interface configuration, identify the preferred default route, and verify LAN connectivity.

### Network Topology

The following diagram illustrates the physical network infrastructure and logical services hosted on the Raspberry Pi, including Pi-hole DNS filtering and WireGuard VPN connectivity.

![Raspberry Pi Network Topology](diagrams/pihole-topology.png)

*Figure 1. Network topology showing the Xfinity gateway, TP-Link Ethernet switch, Raspberry Pi, Pi-hole DNS service, WireGuard VPN, and configured remote clients.*

### Outcome

This phase established a remotely manageable Linux server with predictable IPv4 addressing and connectivity to the home network. The resulting infrastructure provides the foundation for hosting DNS filtering, secure remote access, and network monitoring services.

---
## 2. Pi-hole DNS Deployment & Validation

### Deployment & Configuration

I deployed **Pi-hole v6** on a Raspberry Pi 4 to provide DNS-based advertisement and tracker filtering for devices on my home network.

Pi-hole acts as a DNS server for configured clients, blocking requests to known advertising and tracking domains while allowing legitimate DNS queries to resolve normally.

The service was configured as follows:

| Component | Configuration |
|---|---|
| DNS Server | Pi-hole v6 |
| DNS Server IP | `10.0.0.50` |
| DNS Port | UDP/TCP 53 |
| Web Administration | HTTPS (Port 443) |
| Client DNS Configuration | Manually assigned |
| Filtering Method | Domain-based blocklists |

Because the Xfinity gateway did not provide the necessary controls to assign a custom DNS server network-wide, I manually configured supported devices to use `10.0.0.50` as their DNS resolver.

### DNS Resolution & Filtering Verification

I validated the deployment by sending DNS queries directly to Pi-hole using the Linux `dig` utility.

```bash
dig @10.0.0.50 google.com
dig @10.0.0.50 doubleclick.net
```

**Test 1 — Legitimate DNS Resolution**

The query for `google.com` returned a successful response (`NOERROR`) and a valid IPv4 address:

```text
google.com.       271    IN    A    142.251.210.142
```

This confirmed that Pi-hole successfully resolved a legitimate domain.

**Test 2 — Advertisement Domain Blocking**

The query for `doubleclick.net`, a known advertising domain, returned:

```text
doubleclick.net.    2    IN    A    0.0.0.0
```

The `0.0.0.0` response confirmed that Pi-hole blocked the domain through DNS filtering.

![Pi-hole DNS Validation](screenshots/dns-validation.png)

*Figure 2. DNS verification demonstrating successful domain resolution and advertisement-domain blocking.*

### Pi-hole Dashboard & Monitoring

Pi-hole provides a web-based administrative dashboard for monitoring DNS activity, filtering statistics, and connected clients.

During validation, the dashboard reported:

| Metric | Observed Result |
|---|---:|
| Total DNS Queries | 31,800 |
| Queries Blocked | 3,805 |
| Percentage Blocked | 12.0% |
| Domains on Blocklists | 80,609 |
| Active Clients | 5 |

![Pi-hole Dashboard](screenshots/pihole-dashboard.png)

*Figure 3. Pi-hole dashboard displaying DNS query activity, filtering statistics, and active clients.*

### Outcome

Pi-hole was successfully deployed as a DNS filtering service for configured network clients.

Testing confirmed that legitimate domains resolved correctly while known advertising domains were blocked. This deployment provided practical experience with DNS administration, client resolver configuration, blocklist management, and DNS troubleshooting.

---

## 3. WireGuard VPN & DuckDNS

### VPN Deployment & Configuration

I deployed **WireGuard VPN** using PiVPN on my Raspberry Pi 4 to provide encrypted remote access to my home network.

The objective was to securely access internal network resources and use Pi-hole DNS filtering while connected from outside my home network.

WireGuard establishes encrypted tunnels between the Raspberry Pi and authorized clients, including laptops and mobile devices.

The VPN configuration includes:

| Component | Configuration |
|---|---|
| VPN Protocol | WireGuard |
| Installation & Management | PiVPN |
| VPN Interface | `wg0` |
| VPN Server Address | `10.106.142.1/24` |
| VPN Subnet | `10.106.142.0/24` |
| Listening Port | UDP 51820 |
| VPN Client DNS | `10.106.142.1` |
| Dynamic DNS Provider | DuckDNS |
| Tunnel Mode | Full Tunnel |

### VPN Client Configuration

I used PiVPN to create individual WireGuard configurations for authorized client devices.

```bash
pivpn add
```

Each client receives an individual VPN configuration containing the settings necessary to establish an encrypted connection.

A sanitized, abbreviated example of the client configuration is shown below (key material and other required peer fields omitted):

```ini
[Interface]
Address = <CLIENT_VPN_ADDRESS>
DNS = 10.106.142.1

[Peer]
Endpoint = <YOUR_DDNS_HOSTNAME>:51820
AllowedIPs = 0.0.0.0/0, ::/0
PersistentKeepalive = 25
```

The `AllowedIPs` setting requests full-tunnel routing for IPv4 and IPv6 traffic, while the DNS setting points clients to Pi-hole through the WireGuard interface. Actual IPv6 forwarding and leak protection require separate validation.

Sensitive credentials, including private keys and preshared keys, have been omitted.

### Dynamic DNS with DuckDNS

My home network uses a dynamically assigned public IPv4 address, meaning the address can change periodically.

To prevent these changes from interrupting VPN connectivity, I configured **DuckDNS** to maintain a consistent hostname associated with my home network.

I created a Bash script that updates the DuckDNS record and configured a cron job to execute automatically every five minutes:

```cron
*/5 * * * * ~/duckdns/duck.sh >/dev/null 2>&1
```

This allows VPN clients to connect using a consistent hostname rather than depending on a static public IPv4 address.

The DuckDNS hostname and authentication token have been excluded from the repository for privacy and security.

### Port Forwarding & NAT

WireGuard requires incoming UDP traffic on port `51820` to reach the Raspberry Pi.

I configured port forwarding on my Xfinity gateway with the following settings:

| Setting | Configuration |
|---|---|
| Protocol | UDP |
| External Port | 51820 |
| Internal Port | 51820 |
| Forwarding Destination | `10.0.0.88` |
| Destination Interface | `eth0` |

<p align="left">
  <img src="screenshots/wireguard-port-forwarding.png"
       alt="Xfinity WireGuard Port Forwarding"
       width="450">
</p>

<p align="left">
  <em>Figure 4. Xfinity gateway configuration showing UDP port 51820 forwarded to the Raspberry Pi.</em>
</p>

To support VPN client traffic leaving through Ethernet, I added a NAT masquerading rule for the WireGuard subnet:

```bash
sudo iptables -t nat -A POSTROUTING \
  -s 10.106.142.0/24 \
  -o eth0 \
  -j MASQUERADE
```

This translates traffic originating from the VPN subnet when it exits through the Ethernet interface.

The migration from Wi-Fi to Ethernet introduced routing and NAT challenges, which are discussed in Section 5.

### VPN Connection Verification

I used the following commands to inspect the VPN interface, configured clients, and listening port:

```bash
sudo wg show
pivpn list
sudo ss -lunp | grep 51820
```

These commands provide visibility into WireGuard's listening port, configured peers, handshake timestamps, and network activity. End-to-end verification from a remote client after the Ethernet migration is documented in Section 5.

### Outcome

This phase established the configuration for encrypted remote access using WireGuard, with DuckDNS providing dynamic hostname updates and Pi-hole serving as the VPN client DNS resolver.

The project provided hands-on experience with VPN deployment, client configuration, dynamic DNS, UDP port forwarding, routing, and NAT.

The transition to Ethernet also introduced a real-world troubleshooting scenario involving network interface selection and VPN connectivity.

---
## 4. Docker & Infrastructure Monitoring

### Monitoring Architecture

To improve visibility into system performance and network service availability, I deployed **Uptime Kuma** and **Netdata** on the Raspberry Pi.

These tools provide complementary monitoring capabilities:

- **Uptime Kuma:** Tracks the availability of network devices and services.
- **Netdata:** Provides real-time system performance metrics, including CPU utilization, memory usage, network traffic, and system load.

I used Docker to containerize Uptime Kuma while installing Netdata directly on Raspberry Pi OS.

### Docker & Uptime Kuma Deployment

I installed Docker to manage containerized applications on the Raspberry Pi.

The following is a reproducible example of the Uptime Kuma deployment configuration (not a preserved historical shell command):

```bash
docker run -d \
  --name uptime-kuma \
  --restart unless-stopped \
  -p 3001:3001 \
  -v uptime-kuma:/app/data \
  louislam/uptime-kuma:2.5.5
```

This example configuration includes:

| Component | Configuration |
|---|---|
| Container | Uptime Kuma |
| Docker Image | `louislam/uptime-kuma:2.5.5` |
| Web Interface | TCP 3001 |
| Persistent Storage | Docker named volume |
| Example Restart Policy | `unless-stopped` |

A named Docker volume preserves monitoring configurations and historical availability data independently of the container's lifecycle.

### Service Availability Monitoring

I configured Uptime Kuma to monitor essential components of my network infrastructure.

| Monitored Service | Monitoring Method |
|---|---|
| Xfinity Gateway (Router) | ICMP Ping |
| Internet Connectivity | ICMP Ping |
| Pi-hole DNS Monitor | TCP 53 |
| Raspberry Pi Admin Interface | HTTPS |

These four monitors provide visibility into network connectivity and service availability. At the time of the dashboard capture, all four were reporting **Up**. The historical availability figures were 99.75% for Internet, 99.79% for the DNS monitor, 99.79% for the administration interface, and 99.90% for the router. The event log also recorded temporary interruptions; their exact causes were not established from the dashboard alone.

Monitoring TCP port `53` verifies that the DNS port accepts TCP connections, but does not independently confirm successful DNS resolution or filtering.

![Uptime Kuma Dashboard](screenshots/uptime-kuma-dashboard.png)

*Figure 5. Uptime Kuma dashboard displaying network infrastructure and service availability monitoring.*

### Netdata Performance Monitoring

I installed **Netdata** directly on Raspberry Pi OS to monitor system resource utilization and network performance in real time.

Netdata collects metrics such as:

- CPU utilization and system load
- Memory and swap usage
- Network interface traffic
- Disk activity and storage utilization
- System processes and resource consumption

The monitoring dashboard is accessible locally at:

```text
http://10.0.0.50:19999
```

![Netdata Dashboard](screenshots/netdata-dashboard.png)

*Figure 6. Netdata dashboard displaying Raspberry Pi system performance metrics.*

### Monitoring Verification

I used Docker commands to confirm that the Uptime Kuma container was running and inspect its logs:

```bash
docker ps
docker logs uptime-kuma
```

I also verified the Netdata service using:

```bash
systemctl status netdata
```

These checks help identify service failures, container startup issues, and monitoring application errors.

### Outcome

This phase established a monitoring environment combining containerized service availability checks with real-time Linux performance monitoring.

Uptime Kuma provides historical service availability information, while Netdata offers insight into system resource consumption and network activity.

Because both applications run on the Raspberry Pi, monitoring visibility is limited during a complete Raspberry Pi outage. This represents an opportunity for future improvement through an external monitoring host.

---
## 5. Troubleshooting & Lessons Learned

### WireGuard Connectivity Failure After Ethernet Deployment

One of the most significant challenges during this project occurred when I introduced a wired Ethernet connection to the Raspberry Pi.

The Raspberry Pi was initially connected over Wi-Fi using `wlan0` (`10.0.0.50`). After connecting it to a TP-Link TL-SG108E Gigabit Ethernet switch, I configured `eth0` with a static IPv4 address of `10.0.0.88`.

Although local network services remained accessible, remote WireGuard clients could no longer establish VPN connections while both interfaces were active.

Disconnecting Ethernet restored VPN connectivity, suggesting that the issue was related to the dual-interface network configuration.

### Routing Investigation

I inspected the Linux routing table to identify which interface was preferred for outbound traffic.

```bash
ip route
```

The routing table showed two default routes:

```text
default via 10.0.0.1 dev eth0 proto static metric 100
default via 10.0.0.1 dev wlan0 proto static metric 600
```

Both interfaces were connected to the same `10.0.0.0/24` network.

Because Linux generally prefers the route with the lowest metric when other route characteristics are equal, Ethernet became the preferred outbound interface.

This introduced the possibility of **asymmetric routing**, where incoming WireGuard traffic reached the Raspberry Pi through Wi-Fi while response traffic was routed through Ethernet.

### WireGuard Diagnostics

I investigated the VPN connection using Linux networking utilities:

```bash
sudo wg show
sudo ss -lunp | grep 51820
sudo tcpdump -ni wlan0 udp port 51820
```

The investigation established that:

- WireGuard was listening on UDP port `51820`.
- Incoming handshake attempts reached the Raspberry Pi through `wlan0`.
- Remote clients were not completing new WireGuard handshakes.
- Disconnecting Ethernet restored VPN connectivity.

These findings narrowed the investigation to the Raspberry Pi's network configuration rather than an inactive WireGuard service.

### Port Forwarding & NAT Configuration

To align incoming VPN traffic with the preferred Ethernet interface, I updated the Xfinity gateway's port-forwarding destination to `10.0.0.88`.

I also added a NAT masquerading rule for VPN traffic exiting through Ethernet:

```bash
sudo iptables -t nat -A POSTROUTING \
  -s 10.106.142.0/24 \
  -o eth0 \
  -j MASQUERADE
```

I verified the active routing and NAT configuration using:

```bash
ip -br addr
ip route
sudo iptables -t nat -S POSTROUTING
```

The resulting configuration showed:

| Component | Verified Configuration |
|---|---|
| Ethernet Interface | `eth0` — `10.0.0.88/24` |
| Wi-Fi Interface | `wlan0` — `10.0.0.50/24` |
| WireGuard Interface | `wg0` — `10.106.142.1/24` |
| Ethernet Route Metric | `100` |
| Wi-Fi Route Metric | `600` |
| WireGuard NAT | Masquerading rules for `eth0` and `wlan0` |

Both WireGuard masquerading rules were present in the active NAT configuration. This does not verify persistence after reboot or that forwarding and firewall rules allow all intended traffic.

The screenshot below shows the actual interface addressing, route metrics, and active NAT rules. Public IPv6 addresses have been redacted for privacy.

![Network Routing and NAT Verification](screenshots/routing-nat-verification.png)

*Figure 7. Raspberry Pi network interfaces, routing metrics, and WireGuard NAT masquerading rules (public IPv6 addresses redacted).*

These changes aligned the gateway's forwarding destination and outbound NAT configuration with Ethernet.

### End-to-End Verification

Because the presence of routing and NAT rules does not by itself prove remote connectivity, I tested the VPN from outside the home network:

1. Disabled Wi-Fi on a mobile phone so it connected over its cellular network.
2. Connected the phone to the WireGuard VPN.
3. Ran `sudo wg show` on the Raspberry Pi while generating traffic from the phone.

The output confirmed:

| Field | Observed Result | What It Proves |
|---|---|---|
| Endpoint | Public carrier IP (redacted) | The client connected from outside the LAN, not from `10.0.0.0/24` |
| Latest Handshake | 13 seconds ago | A new handshake completed through the port forward to `10.0.0.88` (`eth0`) |
| Transfer | 980.09 MiB received, 3.08 GiB sent | Traffic was actively flowing through the tunnel |

![WireGuard Remote Handshake Verification](screenshots/wireguard-remote-handshake.png)

*Figure 8. `sudo wg show` output confirming a recent handshake and active data transfer from a remote client on a cellular network (public endpoint IP redacted).*

**Result: Resolved.** Remote WireGuard clients successfully establish connections through the Ethernet interface. Persistence of the NAT rules across a reboot has not yet been tested and is tracked as a follow-up item.

### Additional Challenges

Other issues encountered during the deployment provided opportunities to troubleshoot network reliability and service behavior.

| Challenge | Investigation & Solution |
|---|---|
| Dynamic Public IP Address | Implemented DuckDNS to maintain a consistent hostname for remote VPN clients. |
| Wi-Fi Connectivity | Disabled wireless power saving to improve connection stability. |
| DNS Filtering Limitations | Investigated how alternative DNS resolvers, encrypted DNS, and IPv6 DNS settings can bypass DNS-based filtering. |
| Service Interruptions | Used Uptime Kuma to monitor availability and identify temporary connectivity failures. |

### Key Lessons Learned

This project strengthened my understanding of several important networking and systems administration concepts:

- **Linux Routing:** Understanding route metrics, interface selection, and the impact of multiple interfaces on the same subnet.
- **Network Address Translation:** Configuring and inspecting masquerading rules for VPN traffic.
- **VPN Troubleshooting:** Diagnosing connectivity failures through handshake inspection, socket verification, and packet captures.
- **DNS Administration:** Configuring client resolvers, validating DNS responses, and troubleshooting domain-based filtering.
- **Infrastructure Monitoring:** Using availability checks and performance metrics to identify service interruptions.
- **Linux Administration:** Managing network configurations, Docker containers, and system services through the command line.

### Final Project Outcome

This homelab demonstrates the deployment and administration of multiple network services on a Raspberry Pi 4, including:

- Pi-hole DNS filtering
- WireGuard VPN and DuckDNS
- Static IPv4 addressing and Linux routing
- UDP port forwarding and NAT configuration
- Docker-based uptime monitoring with Uptime Kuma
- Real-time system performance monitoring with Netdata

Beyond deploying individual applications, this project provided practical experience integrating network services, diagnosing connectivity failures, and validating configurations using Linux networking tools.

The most valuable lesson was understanding how seemingly simple infrastructure changes, such as introducing an Ethernet connection, can affect routing behavior and service availability across an entire system.

---
