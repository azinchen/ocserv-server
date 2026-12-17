# NAS (Synology, QNAP and others)

The image runs on NAS units, including those with old vendor kernels such as Synology DSM on 4.4 or 5.10.

## What you set

NAS kernels (Synology DSM on 4.4 and on 5.10 alike) are built without nftables. The image then programs the firewall with iptables-legacy and ipset; it chooses this by itself and says so in the log (`Firewall backend: iptables-legacy with ipset`). A container cannot load kernel modules, so load them on the host once per boot (a boot-up task run as root):

```bash
for m in tun ip6_tables ip6table_filter ip6table_mangle ip_set ip_set_hash_net xt_set; do /sbin/modprobe "$m"; done
```

and give the container the tun device (`devices: [/dev/net/tun]`). If the device node is missing, create it in the same task: `mkdir -p /dev/net; [ -c /dev/net/tun ] || mknod /dev/net/tun c 10 200; chmod 600 /dev/net/tun`.

`FIREWALL_BACKEND` (`auto` by default) forces a backend: `nft` or `iptables`. There is normally no reason to set it.

## What the image handles by itself

Every feature works on both backends: NAT and forwarding, the MSS clamp, gateway mode with per-user gateways, the kill switch, destination bypass, session accounting, the health monitor and `network-diagnostic`. What such a kernel cannot do, and what the image does instead:

| Missing in the kernel | Effect |
|---|---|
| TTL / hop-limit target | `TTL_SET` is skipped with a warning; forwarded traffic keeps its own TTL |
| IPv6 NAT table | `IPV6_NAT=1` cannot masquerade. One warning is logged, and client IPv6 that would have needed NAT is dropped, never sent out un-NATed |
| ip6tables not loaded at all | client IPv6 is not forwarded, with a warning |
| REJECT target | blocked traffic (a `block` gateway, a `block` bypass target, a family a gateway does not carry) is refused by a routing table that holds one `prohibit` route — the client still gets an ICMP error at once. That is before the traffic counters, so `session-report` shows `blocked (rejected)` as 0 |
| next-hop match | the kill switch guards gateways by interface; see [Gateway Mode](Gateway-Mode#on-the-iptables-backend) |

Names of gateways and bypass pools are limited to 16 characters on this backend (ipset names are short); a longer one stops the start with a line that says so.

ocserv's own per-user firewall (`restrict-user-to-routes`, `restrict-user-to-ports` in `ocserv.conf`) is built for nftables and does not work on a kernel without it. Leave those two options off on a NAS.

## Docker Compose

For Synology **Container Manager** (Project → Create, paste the file) or `docker compose` over SSH, after the boot-up task above:

```yaml
services:
  ocserv:
    image: azinchen/ocserv-server:latest
    container_name: ocserv-server
    restart: unless-stopped
    cap_add: [NET_ADMIN]
    devices: [/dev/net/tun]
    sysctls: [net.ipv4.ip_forward=1]
    ports: ["8443:443/tcp", "8443:443/udp"]
    volumes:
      - ./volumes/config:/etc/ocserv
```

DSM's own web server holds port 443, hence `8443` here; forward that port on your router to the NAS. The rest is as in [[Getting Started]].

## Tested

Every change to the image is tested on a Docker host with a NAS-like 4.4 kernel: no nftables, and without the netfilter modules a NAS vendor kernel lacks (TTL target, IPv6 NAT, REJECT).

## Troubleshooting

`no usable firewall: the host kernel has neither nftables nor iptables with ipset` in the log means the modules above are not loaded. See [[Troubleshooting]].
