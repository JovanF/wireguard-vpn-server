# WireGuard VPN Server

## Overview
Personal WireGuard VPN server running on Ubuntu Server VM for secure remote access to home network. Currently configured for local network access with plans to enable remote access pending ISP port forwarding resolution.

## What I Built

- **WireGuard VPN server** on dedicated Ubuntu Server VM
- **Secure tunnel** using modern cryptographic protocols (Curve25519, ChaCha20, Poly1305)
- **Local network access** allowing secure connections from devices on the same network
- **Integration with Pi-hole** for ad-blocking through VPN tunnel

## Architecture

**Server:**
- Ubuntu Server 24.04 LTS VM
- WireGuard listening on UDP port 54321
- Static IP: 192.168.1.252 (DHCP reservation)
- VPN subnet: 10.8.0.0/24

**Client:**
- Windows/Android/iOS WireGuard client
- VPN IP assignment: 10.8.0.2
- DNS routed through Pi-hole (192.168.1.252)
- Full tunnel configuration (AllowedIPs: 0.0.0.0/0)

## Setup Process

### 1. Server Installation

Installed WireGuard on Ubuntu Server:
```bash
sudo apt update
sudo apt install wireguard -y
```

### 2. Key Generation

Generated cryptographic key pairs for server and client:
```bash
cd /etc/wireguard
wg genkey | tee privatekey | wg pubkey | tee publickey
wg genkey | tee client-privatekey | wg pubkey | tee client-publickey
```

WireGuard uses:
- **Curve25519** for key exchange
- **ChaCha20** for encryption
- **Poly1305** for authentication

### 3. Server Configuration

Created `/etc/wireguard/wg0.conf`:
```ini
[Interface]
Address = 10.8.0.1/24
ListenPort = 54321
PrivateKey = [SERVER_PRIVATE_KEY]

# Enable IP forwarding and NAT
PostUp = sysctl -w net.ipv4.ip_forward=1
PostUp = iptables -A FORWARD -i wg0 -j ACCEPT
PostUp = iptables -t nat -A POSTROUTING -o enp0s3 -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT
PostDown = iptables -t nat -D POSTROUTING -o enp0s3 -j MASQUERADE

[Peer]
PublicKey = [CLIENT_PUBLIC_KEY]
AllowedIPs = 10.8.0.2/32
```

**Key configuration elements:**
- IP forwarding enables routing between VPN and LAN
- iptables rules handle NAT for outbound traffic
- Peer section authorizes client's public key

### 4. Client Configuration

Created client config with:
```ini
[Interface]
PrivateKey = [CLIENT_PRIVATE_KEY]
Address = 10.8.0.2/32
DNS = 192.168.1.252

[Peer]
PublicKey = [SERVER_PUBLIC_KEY]
Endpoint = 192.168.1.252:54321
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
```

**Important settings:**
- DNS points to Pi-hole for ad-blocking through VPN
- AllowedIPs = 0.0.0.0/0 routes all traffic through tunnel
- PersistentKeepalive maintains connection through NAT

### 5. Service Activation

Enabled and started WireGuard:
```bash
systemctl enable wg-quick@wg0
systemctl start wg-quick@wg0
```

Verified operation:
```bash
wg show
```

## Testing & Verification

**Local connectivity tests:**
- ✅ Client successfully connects to VPN server on local network
- ✅ Handshake completes and traffic flows through tunnel
- ✅ Can ping VPN server (10.8.0.1) from client
- ✅ Can access Pi-hole (192.168.1.252) through VPN tunnel
- ✅ DNS queries route through Pi-hole for ad-blocking

**Connection verification:**
```bash
ping 10.8.0.1          # VPN server
ping 192.168.1.252     # Pi-hole through tunnel
nslookup google.com    # Verify DNS routing
```

## Current Status & Limitations

**Working:**
- VPN server running and stable
- Local network connections successful
- Secure tunnel encryption active
- Pi-hole integration functional

**In Progress:**
- **Remote access (port forwarding):** ISP appears to block incoming connections on residential plan
- Attempted port forwarding configuration on TP-Link AXE5400 router
- Tested with DMZ (forwarding all ports) - still blocked
- Likely requires ISP business plan or alternative solution (Tailscale/ZeroTier)

## Troubleshooting Journey

**Challenge 1: Typo in cryptographic keys**
- Issue: VPN tunnel failed to establish handshake
- Cause: Single character typo when manually transcribing keys (lowercase 'o' instead of uppercase 'O')
- Solution: Set up SSH access to enable copy/paste, eliminating transcription errors
- Learning: Cryptographic keys are case-sensitive; one wrong character breaks everything silently

**Challenge 2: Port forwarding limitations**
- Issue: External connections timeout despite correct router configuration
- Tested: Multiple ports (51820, 54321), UPnP, DMZ mode
- Conclusion: ISP blocks incoming connections on residential internet plan
- Next steps: Contact ISP or explore NAT traversal solutions (Tailscale, ZeroTier)

## Skills Demonstrated

- Linux server administration and service management
- VPN configuration and cryptographic key management
- Network architecture (subnets, routing, NAT)
- iptables firewall rules
- Troubleshooting connectivity issues
- SSH remote access configuration
- Understanding ISP network restrictions

## Security Considerations

- Private keys never transmitted or exposed
- All VPN traffic encrypted end-to-end
- No logs stored (WireGuard is stateless)
- Firewall rules restrict VPN access to authorized clients only
- DNS queries protected from ISP snooping when using VPN

## Next Steps

1. Contact ISP to inquire about port forwarding availability on residential plan
2. Research alternative solutions: Tailscale or ZeroTier for NAT traversal
3. Consider IPv6-based access if ISP provides native IPv6
4. Implement automated key rotation for enhanced security
5. Add additional client configurations for mobile devices

## Resources

- WireGuard official documentation: https://www.wireguard.com
- Ubuntu WireGuard setup guide: https://ubuntu.com/server/docs/wireguard-vpn
- Port forwarding troubleshooting: ISP-specific limitations

---

**Project Status:** Functional for local network use. Remote access pending ISP resolution.
