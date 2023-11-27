## Network Scanning with NMAP (Internet Message Access Protocol) is primarily associated with email communication and is not directly related to network scanning. Network scanning is typically associated with tools like NMAP (Network Mapper), which is used to discover hosts and services on a computer network.

## Reading Material

### What is a Port Scanner and How Does it Work?

1. **What is a port? Describe it with an analogy that would help a family member understand:**
   - A port is like a door on a house. If a house represents a computer, the doors (ports) allow different types of information to enter and leave. Each door (port) is assigned a specific function, much like how different doors in a house lead to different rooms.

2. **What does a port scanner send to a port to check the current status?**
   - A port scanner sends a series of data packets to the target device's ports. The scanner analyzes the response (if any) to determine if the port is open, closed, or filtered.

3. **When a port scanner sends a request to connect, what are the three possible responses? Describe them:**
   - **Open:** If the target system responds to the port scanner, indicating that it accepted the connection request, the port is considered open.
   - **Closed:** If the target system responds to the port scanner, indicating that it rejected the connection request, the port is considered closed.
   - **Filtered:** If there is no response from the target system or if the response is not interpretable, the port may be considered filtered. This could be due to a firewall or other security measures.

### What is the difference between TCP and UDP?

- **TCP (Transmission Control Protocol):**
  - Connection-oriented protocol.
  - Ensures reliable, ordered, and error-checked delivery of data.
  - Suitable for applications where data integrity is crucial, such as file transfers and web browsing.

- **UDP (User Datagram Protocol):**
  - Connectionless protocol.
  - Faster but less reliable than TCP, as it doesn't guarantee delivery or order of packets.
  - Suitable for real-time applications like online gaming and video streaming.

### Common Ports:

- **Telnet (Port 23):**
  - Telnet is an unencrypted, text-based protocol for remote access to a device's command-line interface.

- **SSH (Port 22):**
  - SSH (Secure Shell) is a secure, encrypted protocol used for secure remote access and command execution.

- **DNS (Port 53):**
  - DNS (Domain Name System) resolves domain names to IP addresses.

- **SMTP (Port 25):**
  - SMTP (Simple Mail Transfer Protocol) is used for sending emails.

- **HTTP (Port 80):**
  - HTTP (Hypertext Transfer Protocol) is used for unencrypted web traffic.

- **HTTPS (Port 443):**
  - HTTPS (Hypertext Transfer Protocol Secure) is used for secure, encrypted web traffic.

- **RDP (Port 3389):**
  - RDP (Remote Desktop Protocol) is used for remote desktop connections.

- **Ping:**
  - Ping doesn't use a specific port; it's an ICMP (Internet Control Message Protocol) echo request and reply tool used to test network connectivity.

## Additional Resources:

#### Port Scanning:
- [Varonis - Port Scanning Techniques](https://www.varonis.com/blog/port-scanning-techniques)

#### Common Ports:
- [Professor Messer - Common Ports (N10-008)](https://www.professormesser.com/network-plus/n10-008/n10-008-video/common-ports-n10-008/)

#### Understanding Computer Ports:
- [Cloudflare - What is a Computer Port?](https://www.cloudflare.com/learning/network-layer/what-is-a-computer-port/)
