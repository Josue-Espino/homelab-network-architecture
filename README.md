# Homelab Network Architecture

## Overview

This project documents the network architecture of my Raspberry Pi homelab.

The environment combines:

- Aquila PRO M30 router
- DHCP
- Pi-hole DNS
- Raspberry Pi Linux server
- Docker and Docker Compose
- Nginx Proxy Manager
- Uptime Kuma monitoring
- SSH remote administration
- Local DNS
- Docker bridge networking

The infrastructure was configured and validated through hands-on testing using Linux networking tools, Docker commands, DNS queries, and service connectivity tests.

---

## Network Topology

```text
                         INTERNET
                            |
                            |
                  +-------------------+
                  |  Aquila PRO M30   |
                  |   192.168.200.1   |
                  |                   |
                  | Gateway + DHCP    |
                  +---------+---------+
                            |
                            |
                     192.168.200.0/24
                            |
              +-------------+-------------+
              |                           |
              |                           |
              v                           v
       Client Devices              Raspberry Pi
       192.168.200.x               192.168.200.178
                                          |
                     +--------------------+--------------------+
                     |                    |                    |
                     v                    v                    v
                  Pi-hole              Docker                SSH
                   DNS :53             Services               :22
                                          |
                              +-----------+-----------+
                              |                       |
                              v                       v
                       Nginx Proxy               Uptime Kuma
                        Manager                  Monitoring

## Network Configuration

### Router

**Device:** Aquila PRO M30

**IP Address:** `192.168.200.1`

**Role:**

- Default gateway
- DHCP server
- Internet connectivity
- Local network routing

The router provides DHCP addressing for devices on the `192.168.200.0/24` network.

---

### Raspberry Pi

**IP Address:** `192.168.200.178`

**Operating System:** Debian Linux

**Role:**

- Homelab server
- Pi-hole DNS server
- Docker host
- Uptime Kuma host
- Nginx Proxy Manager host
- SSH administration

The Raspberry Pi uses a static IP address so that network services remain reachable at a predictable address.

---

## IP Addressing

| Device / Service | IP Address | Role |
|---|---:|---|
| Router | `192.168.200.1` | Gateway / DHCP |
| Raspberry Pi | `192.168.200.178` | Homelab server |
| Client devices | `192.168.200.x` | Network clients |

**Network:** `192.168.200.0/24`

**Default Gateway:** `192.168.200.1`

**Raspberry Pi:** `192.168.200.178`

---

## DNS

Pi-hole provides DNS services for the homelab.

**DNS Server:**

`192.168.200.178`

Pi-hole is responsible for:

- DNS resolution
- DNS-based advertisement blocking
- Local DNS records
- Providing DNS services to network clients

Network clients can use the Raspberry Pi as their DNS server while the router remains the default gateway.

---

## Docker Services

Docker is used to host several homelab applications on the Raspberry Pi.

### Nginx Proxy Manager

Nginx Proxy Manager provides reverse proxy functionality for web-based services.

Its role includes:

- Reverse proxying
- HTTPS termination
- Domain-based routing
- SSL certificate management
- Forwarding requests to internal services

### Uptime Kuma

Uptime Kuma provides monitoring for homelab services.

It is used to monitor:

- Service availability
- HTTP/HTTPS endpoints
- Network connectivity
- Service uptime

---

## SSH Administration

SSH is used for remote administration of the Raspberry Pi.

**SSH Port:** `22`

SSH provides command-line access for:

- System administration
- Docker management
- Service configuration
- Log inspection
- Network troubleshooting
- System updates

---

## Network Validation

The network configuration was validated using standard Linux and networking tools.

Examples include:

- `ip addr`
- `ip route`
- `ping`
- `dig`
- `nslookup`
- `curl`
- `docker ps`
- `docker network ls`

These tools were used to verify IP configuration, routing, DNS resolution, container networking, and service connectivity.

## Docker Network Architecture

Docker provides isolated networking for containerized applications running on the Raspberry Pi.

The homelab uses Docker bridge networking to allow containers to communicate with each other and with the host system.

### Docker Networks

The primary Docker network used by the reverse proxy stack is:

`proxy`

Containers connected to this network can communicate with each other using Docker's internal networking.

### Reverse Proxy Traffic Flow

External web traffic follows this general path:

```text
Internet
   |
   v
Router
   |
   v
Raspberry Pi
   |
   v
Nginx Proxy Manager
   |
   +-------------------+
   |                   |
   v                   v
Web Service       Uptime Kuma
```

Nginx Proxy Manager acts as the entry point for web-based services that are exposed through the reverse proxy.

---

## Service Access

Services are accessed through different methods depending on their role.

| Service | Access Method | Purpose |
|---|---|---|
| Router | Web interface | Network configuration |
| Pi-hole | Web interface / DNS | DNS management |
| Nginx Proxy Manager | Web interface | Reverse proxy management |
| Uptime Kuma | Web interface | Monitoring |
| Raspberry Pi | SSH | System administration |
| Docker | CLI / Portainer | Container management |

---

## Security

The homelab uses several basic security controls.

These include:

- SSH remote administration
- Firewall configuration
- Restricted service exposure
- Docker network isolation
- HTTPS through Nginx Proxy Manager
- DNS filtering through Pi-hole
- Regular system and container updates

Services that do not require external access are kept on the internal network.

---

## Troubleshooting Methodology

Network and service problems are investigated from the lowest layer upward.

The general troubleshooting process is:

1. Verify physical or network connectivity.
2. Verify the device has the expected IP address.
3. Verify the default gateway.
4. Test connectivity with `ping`.
5. Test DNS resolution with `dig` or `nslookup`.
6. Verify Docker containers are running.
7. Verify Docker network connectivity.
8. Verify the application is listening on the expected port.
9. Test HTTP or HTTPS connectivity with `curl`.
10. Review application and container logs.

This approach helps isolate whether a problem originates from the network, DNS, Docker, reverse proxy, or application layer.

---

## Project Goals

The goal of this project is to build and document a functional home network while developing practical infrastructure and networking skills.

This project demonstrates experience with:

- Linux networking
- TCP/IP fundamentals
- DNS
- DHCP
- Docker networking
- Reverse proxies
- HTTPS
- Network troubleshooting
- Service monitoring
- Remote administration
- Infrastructure documentation

---

## Current Network and Access Boundaries

**Review status:** Audited  
**Last reviewed:** September 2026

This repository describes the current homelab LAN architecture centered on `192.168.200.0/24`.

The current network includes the router at `192.168.200.1` and Raspberry Pi infrastructure at `192.168.200.178`. The security monitoring environment documented in the separate infrastructure stack uses Wazuh at `192.168.200.180`.

### Service exposure model

The architecture distinguishes between infrastructure services and management interfaces:

| Service / Interface | Role | Intended boundary |
|---|---|---|
| DNS | Network service | Internal homelab network |
| SSH | System administration | Trusted management sources |
| Nginx Proxy Manager 80/443 | Reverse-proxy traffic | Service-facing |
| Nginx Proxy Manager 81 | Administrative interface | Trusted management sources |
| Uptime Kuma | Monitoring | Internal service / management access |
| Wazuh | Security management | Trusted homelab management access |

The exact firewall implementation for each service is maintained in the relevant project documentation. This architecture document describes the intended role and trust boundary rather than serving as the authoritative firewall configuration.

### Historical project note

Some older repositories in the homelab portfolio use different lab networks, including `192.168.56.0/24`. Those addresses represent historical or isolated exercises and should not be interpreted as part of the current `192.168.200.0/24` homelab.

**No live network configuration was changed as part of this documentation update.**
