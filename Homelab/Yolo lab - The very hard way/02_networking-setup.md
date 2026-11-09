# Homelab Networking: Reaching the Lab from the Home LAN

> **Status:** done and validated (LAN client → lab VMs, SSH/HTTP; lab → Internet).

## 1. Context and constraint

The lab (Kubernetes cluster + helper VMs) lives on a private subnet, `192.168.33.0/24`, on an
internal Hyper-V vSwitch, behind an OPNsense VM. The goal is to reach it from any
machine of my home LAN (`192.168.1.0/24`), e.g. to SSH into the nodes or browse apps exposed
by the cluster.

**Constraint:** the ISP box (`192.168.1.1`) is not configurable.  
It cannot add static routes, VLANs or anything else, so it will never know that `192.168.33.0/24` exists behind
`192.168.1.43`.

**Consequence:** the box can't route to the lab, so the *clients* must be told. Each client that
needs the lab gets a static route pointing straight at OPNsense, which then becomes the
**only L3 hop** between the home LAN and the lab. The box is still in the physical path,
but only as an L2 switch for this traffic.

## 2. Topology

![general](.draws/draft-topo-cka.png)

![flow](.draws/02_netsetup.drawio.png)

| Item | Value |
|---|---|
| Home LAN | `192.168.1.0/24`, gateway = ISP box `192.168.1.1` |
| OPNsense WAN | `192.168.1.43` on the **external** vSwitch (bridged to the physical NIC). Reserve this address in the box DHCP |
| OPNsense LAN | `192.168.33.254` on the **internal** vSwitch `Homelab` |
| Lab VMs | `192.168.33.10-14`, default gateway `192.168.33.254` |
| Cilium LB-IPAM pool | `192.168.33.100-150` (announced in L2 by Cilium) |

## 3. How a packet travels (LAN client → lab VM)

1. The client looks up `192.168.33.12`: its routing table matches the static route and
   picks next hop `192.168.1.43` (not the box).
2. It ARPs for `192.168.1.43` and sends the frame to OPNsense's WAN MAC. The box only
   forwards the Ethernet frame (L2): no TTL decrement, no NAT, no L3 filtering.
3. OPNsense checks its firewall, routes to `192.168.33.0/24` and delivers the packet with
   the **original source IP** (`192.168.1.36`) kept intact.
4. The VM answers to `192.168.1.36`. Off its subnet, so it sends to its default gateway
   `192.168.33.254` (OPNsense), which routes it back to the WAN side and straight to the
   client, on the same L2 segment.

Internet traffic from the lab is unrelated: VMs → OPNsense → box (OPNsense default gateway)
→ Internet, with the usual automatic outbound NAT behind `192.168.1.43`.

## 4. Configuration

### 4.1 Hyper-V

- External vSwitch bound to the physical NIC (OPNsense WAN side).
- Internal vSwitch `Homelab` (lab side), no host NAT. OPNsense is the only gateway.
- OPNsense VM has two vNICs, one on each vSwitch.

### 4.2 OPNsense

**Interfaces**

- WAN: `192.168.1.43`, upstream gateway `192.168.1.1`.
  Uncheck **Block private networks** (the clients are RFC1918 addresses arriving on the WAN).
- LAN: `192.168.33.254/24`.

**Alias** (*Firewall → Aliases*)

| Name | Type | Content |
|---|---|---|
| `lab_clients` | Host(s) | home LAN machines that have the static route (e.g. `192.168.1.36`, `192.168.1.30`) |

**Firewall rules** (keep them *stateful*, the default)

| Interface | Direction | Source | Destination | Action |
|---|---|---|---|---|
| WAN | in | `192.168.1.0/24` (or `lab_clients`) | `192.168.33.0/24` | Pass |
| LAN | in | `192.168.33.0/24` | any | Pass |

> The first iteration used *stateless* rules (IN/OUT, both directions). They aren't needed
> for routed traffic: a stateful rule on the initiating side already allows the replies.
> Prefer stateful, it is the default and easier to reason about.

**Outbound NAT** (*Firewall → NAT → Outbound*)

1. Mode: **Hybrid outbound NAT rule generation** (manual rules are evaluated before the
   automatic ones).
2. Add this rule on **WAN**, *above* the automatic rules:

| Interface | Source | Destination | Action |
|---|---|---|---|
| WAN | `192.168.33.0/24` | `lab_clients` | **Do not NAT** |

**Why this rule is essential, and why the direction matters.** Without it, the automatic
rule masquerades every packet leaving the WAN behind `192.168.1.43`, *including the replies*
to LAN clients. The client then receives an answer from `192.168.1.43` to a connection it
opened towards `192.168.33.x`, and drops it. The rule must match
**source = lab, destination = clients**. My first draft had it the other way round
(destination = lab), which never matched anything useful.

**Why not `192.168.1.0/24` as the destination?** A no-NAT rule on the whole subnet would
also apply to the ISP box and to any device *without* the static route. Those can't answer
a source address in `192.168.33.0/24`, so the lab would lose, for example, DNS via
`192.168.1.1`. Restricting it to an alias keeps the NAT for everything else.

### 4.3 Clients (one-time, per machine)

Windows (persistent, elevated shell):

```powershell
route -p add 192.168.33.0 mask 255.255.255.0 192.168.1.43
```

Linux:

```bash
sudo ip route add 192.168.33.0/24 via 192.168.1.43
```

Then add the machine's IP to the `lab_clients` alias on OPNsense.

### 4.4 Lab VMs

The default gateway of every VM must be `192.168.33.254`. (Cluster nodes: set it in the
netplan/Ansible provisioning, see `01_setup-hyperv.md`.)

## 5. Verification

| Check | Expected |
|---|---|
| `tracert 192.168.33.12` from the client | hop 1 = `192.168.1.43`, then the VM. **The box (`192.168.1.1`) never appears** |
| `ssh louis@192.168.33.10` from the client | connects |
| From a VM: `ping 192.168.1.1`, `curl -I https://example.com` | both work (box still NATed, Internet OK) |
| OPNsense *Firewall → Diagnostics → States* | one state, client IP as source, no NAT translation |

## 6. Troubleshooting

| Symptom | Likely cause |
|---|---|
| Client can't reach any lab IP, ping to OPNsense WAN works | missing/typo'd static route, or WAN rule missing |
| SYN reaches the VM but the connection never completes | outbound NAT masquerading the replies: check the *Do not NAT* rule (source/destination direction, rule order) |
| Traffic stops at OPNsense WAN | "Block private networks" still enabled on WAN |
| Lab VM can't resolve names / reach `192.168.1.1` | no-NAT scope too wide: restrict it to the `lab_clients` alias |
| Asymmetric routing suspected | check the VM default gateway is `.254`, not the old `.1` |

Useful tools: *Interfaces → Diagnostics → Packet Capture* on both WAN and LAN, and
*Firewall → Log Files → Live View*.

## 7. Alternatives considered

- **VLANs + inter-VLAN routing:** simplest design, but requires control over the router/switch.
  Not possible with this box.
- **Plug OPNsense directly on the ISP box as the "real" router** (box in bridge mode, or
  OPNsense as the home router): removes the per-client routes, but changes the whole home
  network and needs a spare NIC/machine.
- **Subnet router / VPN (Tailscale, WireGuard)** or **portproxy on the Hyper-V host:** work
  without client routes, at the cost of extra moving parts.