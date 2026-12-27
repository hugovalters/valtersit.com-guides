> 📖 **Original article:** [DNS Leaks: The Silent Privacy Killer in Your VPN](https://www.valtersit.com/guides/networking/DNS_Leaks-The_Silent_Privacy_Killer_in_Your-Secure-VPN/)
> *Mirror of the full guide published on [valtersit.com](https://www.valtersit.com)*

---

I once spent three hours on a client call convinced their WireGuard tunnel was airtight. `curl ifconfig.me` returned the VPS exit IP. Traffic counters looked clean. Then I ran `tcpdump -ni eth0 port 53` on the workstation and watched a steady drip of queries to `192.168.1.1` — the office router — resolving everything from `slack.com` to `internal-jira.corp.local`. The VPN was working perfectly. The DNS was not going through it. Nobody had noticed for eleven months.

That asymmetry is the entire problem. A VPN encrypts your transport. It does not, by default, encrypt your name resolution. The OS resolver doesn't care about your tunnel interface — it asks whoever `resolv.conf`, `nsswitch.conf`, or the platform's name resolution stack tells it to ask. If that's your ISP's resolver, your VPN provider's "no logs" policy is a marketing slogan protecting a stream of metadata you're leaking in cleartext.

This is for sysadmins, security engineers, and homelab operators who already know their way around a terminal. By the end you'll be able to detect DNS leaks with packet-level evidence, kill them on Linux, macOS, Windows, and at the router, and write a regression test that catches the leak the next time an OS update silently reverts your config.

:::note[TL;DR]
- A VPN encrypts payload traffic. DNS queries are separate UDP packets that frequently bypass the tunnel entirely.
- Three leak classes matter: resolver leaks, interface leaks, and the IPv6 leak everyone forgets.
- `tcpdump -ni [physical-iface] port 53` is the only test that tells the truth. Web-based leak tests only exercise the browser's resolver path.
- The durable fix is an nftables/iptables egress rule blocking port 53 on the physical interface — not a `resolv.conf` sed script that gets clobbered on the next DHCP renew.
:::

## Prerequisites

- Root/sudo on the target machine.
- `dig` (bind9-dnsutils or bind-utils), `tcpdump`, and `ss` installed.
- On Linux: `systemd-resolved` present (most distros) or `openresolv` for Alpine/Void/BSD-ish.
- On Windows: PowerShell 5.1+ and admin rights for NRPT edits.
- A VPN you can actually control (WireGuard, OpenVPN). If you're on a black-box consumer client, you'll be working around it, not with it.

## Why Your VPN Doesn't Fix DNS

### The two planes: transport vs. resolution

Your TCP and UDP payloads traverse the tunnel because the routing table says so. Your DNS query is just another UDP packet — but the resolver library doesn't consult the routing table for *which server to ask*. It consults `/etc/resolv.conf` (or the platform equivalent). Those are two independent decisions, and nothing in a stock VPN client makes them agree.

"Full tunnel" and "split tunnel" describe routing policy. Neither term makes any claim about the resolver. That's why a "full tunnel" VPN with a leaked resolver is still a full tunnel VPN — it's just also a full tunnel metadata leak.

### The three leak classes

1. **Resolver leak** — queries are sent to the ISP or a LAN resolver, either in the clear or over the tunnel to a server that forwards them upstream to your ISP anyway.
2. **Interface leak** — queries are routed to the correct VPN DNS server, but the source IP is bound to the physical NIC, so they egress outside the tunnel.
3. **IPv6 leak** — you disabled IPv4 leaks and forgot that the OS still has a global IPv6 address and a router-advertised DNS server. This is the most common one in 2026.

### Why providers don't fix this for you

---

> **⚠️ TRUNCATED** — This is a shortened mirror.
> Full guide (with all configs, diagrams and examples): **[https://www.valtersit.com/guides/networking/DNS_Leaks-The_Silent_Privacy_Killer_in_Your-Secure-VPN/](https://www.valtersit.com/guides/networking/DNS_Leaks-The_Silent_Privacy_Killer_in_Your-Secure-VPN/)**
