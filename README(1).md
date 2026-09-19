# Remote Network Access Lab — Tailscale Subnet Router + RDP

Part of my [LindfoSec](https://lindfosec.com) portfolio — practical, hands-on cybersecurity work, documented honestly as I build it.

**Status:** Practice lab, completed on my home network ahead of a live client deployment.

## Objective

Before setting up remote vulnerability-scanning access for a live client engagement, I built and tested a subnet-routing setup on my own home network first — proving I could reach devices with *no software installed on them at all*, using a single gateway machine and an encrypted tunnel.

## Why This Matters

The client engagement this supports is based in Nigeria; I work remotely from Spain. Vulnerability scanners like Qualys and Nessus need to reach internal devices directly — but those devices sit behind a closed network I have no physical access to. Rather than asking a non-technical client to configure something I hadn't verified myself, I tested the entire mechanism on my own network first.

## Setup

| Device | Role |
|---|---|
| 1 desktop | Configured as the subnet router (stands in for the client's on-site machine) |
| 1 laptop | Simulates my own remote connection from abroad |
| 2 phones + 1 tablet | Left completely untouched, no software installed — target devices used purely to prove the tunnel works end to end |

## Steps

1. Installed [Tailscale](https://tailscale.com) (a WireGuard-based mesh VPN) on both the laptop and desktop, joined to the same private network.
2. Found the desktop's local network range via `ipconfig`.
3. Ran the following on the desktop, turning it into a subnet router:
   ```bash
   tailscale up --advertise-routes=192.168.1.0/24
   ```
4. Approved the advertised route from the Tailscale admin console.
5. From the laptop — with no direct connection to the home Wi-Fi — pinged a phone's local IP address directly.

## Result

The ping succeeded. The laptop reached a device on the home network purely through the tunnel and the desktop acting as gateway, with zero software installed on the target device itself.

![Tailscale admin console showing two connected machines, IP addresses and machine names partially redacted](tailscale_admin_console_redacted.png)

*Screenshot redacted: email addresses fully removed, IP addresses trimmed to their first two octets, machine names trimmed to the "desktop-" prefix.*

**Ping test output, run from the laptop:**

![Successful ping test to a phone on the home network, IP address redacted to the first two octets](ping_successful_redacted.png)

```
Pinging [redacted] with 32 bytes of data:
Reply from [redacted]: bytes=32 time=133ms TTL=64
Reply from [redacted]: bytes=32 time=150ms TTL=64
Reply from [redacted]: bytes=32 time=152ms TTL=64
Reply from [redacted]: bytes=32 time=57ms TTL=64

Ping statistics for [redacted]:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 57ms, Maximum = 152ms, Average = 123ms
```

*4 packets sent, 4 received, 0% loss — confirming a stable, working connection through the subnet router, not a one-off fluke.*

## Takeaway

This confirms the exact mechanism needed for remote vulnerability scanning against a client's internal network — a single lightweight install on one on-site machine, nothing required on any other device, and a connection that works regardless of the physical distance between me and the client's office.

---

## Part 2 — Full Remote Control via RDP

Reaching a device is one thing; actually controlling it — to install a scanning agent, run a tool, or troubleshoot something — is another. Part 2 tested that second layer: full Remote Desktop access through the same Tailscale tunnel, not just a ping.

### Objective

Prove that I can remotely log into and control a machine through the Tailscale connection — the exact mechanism needed to install something like the Qualys Cloud Agent directly on a client's machine, without needing someone on-site to do it for me.

### Setup

- **Desktop** — Windows 10 Pro (required edition for RDP hosting — Windows Home cannot act as an RDP host)
- **Remote Desktop** enabled via Settings → System → Remote Desktop
- **Laptop** — used the built-in Remote Desktop Connection app (included in every Windows edition)

### Steps

1. Confirmed the desktop's Windows edition supported RDP hosting (Pro, Enterprise, or Education required).
2. Enabled Remote Desktop on the desktop.
3. Found the desktop's Tailscale IP address (the same `100.x.x.x` address from Part 1 — not the local `192.168.x.x` one).
4. On the laptop, opened Remote Desktop Connection and entered the desktop's Tailscale IP as the connection target.
5. Authenticated with the desktop's Windows username and password.

![Remote Desktop Connection dialog, ready to enter the Tailscale IP as the target computer](rdp_connection_dialog.png)

### Result

Connection successful. Full remote desktop control was established purely through the Tailscale tunnel — no direct network access, no port forwarding, no exposure to the public internet.

### Takeaway

Together, Part 1 and Part 2 prove the complete toolkit needed for remote vulnerability management work on a client's network: reachability for scanning tools (Part 1), and full control when a hands-on step — like installing an agent — can't be avoided (Part 2). Both run through the same secure tunnel, with nothing exposed to the open internet at any point.

**A security note worth flagging in real engagements:** RDP is a frequent ransomware entry point *specifically when exposed directly to the public internet*. Tunnelling it through Tailscale instead — never opening it to the internet directly — is the safe way to use it, and checking whether a client already has RDP exposed publicly is itself a real, high-value finding worth looking for during any discovery phase.

## Tools Used

- [Tailscale](https://tailscale.com) — WireGuard-based mesh VPN, free tier
- Windows `ipconfig` / `ping` — built-in network diagnostics

---

*Part of an ongoing series documenting real, in-progress cybersecurity work. See more at [lindfosec.com](https://lindfosec.com).*
