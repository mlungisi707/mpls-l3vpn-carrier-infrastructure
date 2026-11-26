<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=230&section=header&text=MPLS%20L3VPN%20Carrier%20Lab&fontSize=50&fontColor=ffffff&fontAlignY=38&desc=Two%20customers%2C%20overlapping%20subnets%2C%20one%20shared%20MPLS%20core&descSize=17&descAlignY=60&animation=fadeIn" width="100%" alt="MPLS L3VPN Carrier Lab banner"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3500&pause=900&color=38BDF8&center=true&vCenter=true&width=780&lines=Two+customers+on+one+shared+MPLS+core;OSPF+and+LDP+underlay%2C+MP-BGP+VPNv4+overlay;Same+destination+IP%2C+different+customer+site" alt="Typing animation"/>

<br/>

![Cisco CML](https://img.shields.io/badge/Cisco%20CML-Lab-049fd9?style=for-the-badge&logo=cisco&logoColor=white)
![IOSv](https://img.shields.io/badge/IOSv-Routers-1ba0d7?style=for-the-badge)
![MPLS LDP](https://img.shields.io/badge/MPLS-LDP-0e7490?style=for-the-badge)
![MP-BGP](https://img.shields.io/badge/MP--BGP-VPNv4-d97706?style=for-the-badge)
![VRF](https://img.shields.io/badge/VRF-RD%20%2F%20RT-7c3aed?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

[Overview](#-overview) · [Topology](#-topology) · [Design](#-design-summary) · [Evidence](#-evidence-walkthrough) · [Results](#-test-results) · [Limitations](#-observations-and-limitations) · [Next steps](#-possible-next-steps)

</div>

---

## 📌 Overview

This lab builds a small service provider network in Cisco Modeling Labs (CML) with four IOSv provider routers (`P-Core`, `PE-1`, `PE-2`, `PE-3`) and four customer routers. Two customers, A and B, share the same MPLS backbone. Each customer gets its own VRF, and both customers deliberately use the same subnets, `172.16.1.0/24` at the branch and `172.16.2.0/24` at the HQ.

MPLS Layer 3 VPN lets a provider give many customers private IP connectivity over one shared network. The PE routers keep one routing table (VRF) per customer and exchange the customer routes with MP-BGP. Customer traffic crosses the core inside two labels: an outer transport label that reaches the remote PE, and an inner VPN label that tells that PE which customer the packet belongs to.

Everything below is written from screenshots of real device output. Items that were not captured are marked **➖ Not captured** in the results table and listed under the observations.

**Highlights**

- Overlapping prefixes `172.16.1.0/24` and `172.16.2.0/24` exist twice in the VPNv4 table, once under RD `100:1` and once under RD `200:1`.
- Underlay: `P-Core` has 3 OSPF neighbors in FULL state and 3 operational LDP sessions.
- `PE-3` hosts both VRFs and has VPNv4 sessions to `2.2.2.2` and `3.3.3.3`.
- PE-1's CEF entry shows the two-label stack: VPN label 22 and transport label 18.
- SSH to the same address `172.16.2.1` lands on `CE3-CustA-HQ` from Customer A and on `CE4-CustB-HQ` from Customer B.
- Customer A pings to Customer B addresses fail, and the `P-Core` routing table holds no customer routes.

---

## 🗺️ Topology

```mermaid
flowchart LR
    CE1["CE1-CustA-Branch"] ---|192.168.12.0/24| PE1["PE-1<br/>2.2.2.2"]
    PE1 ---|10.12.1.0/24| P["P-Core<br/>1.1.1.1"]
    CE2["CE2-CustB-Branch"] ---|192.168.24.0/24| PE2["PE-2<br/>3.3.3.3"]
    PE2 ---|10.23.1.0/24| P
    P ---|10.34.1.0/24| PE3["PE-3 (shared)<br/>4.4.4.4"]
    PE3 ---|192.168.36.0/24| CE3["CE3-CustA-HQ"]
    PE3 ---|192.168.47.0/24| CE4["CE4-CustB-HQ"]
```

![CML topology](images/01-topology.png)
*Figure 1 – CML topology: P-Core in the middle, PE-1, PE-2 and PE-3 around it, and four customer sites.*

### Addressing

| Device | Interface | Address | Connected to |
|---|---|---|---|
| P-Core | Loopback0 | 1.1.1.1/32 | – |
| P-Core | Gi0/0 | 10.12.1.2 | PE-1 Gi0/0 |
| P-Core | Gi0/1 | 10.23.1.2 | PE-2 Gi0/0 |
| P-Core | Gi0/2 | 10.34.1.2 | PE-3 Gi0/0 |
| PE-1 | Loopback0 | 2.2.2.2/32 | – |
| PE-1 | Gi0/0 | 10.12.1.1 | P-Core Gi0/0 |
| PE-1 | Gi0/1 (VRF Customer_A) | 192.168.12.1 † | CE1 Gi0/0 |
| PE-2 | Loopback0 | 3.3.3.3/32 | – |
| PE-2 | Gi0/0 | 10.23.1.1 | P-Core Gi0/1 |
| PE-2 | Gi0/1 (VRF Customer_B) | 192.168.24.1 † | CE2 Gi0/0 |
| PE-3 | Loopback0 | 4.4.4.4/32 | – |
| PE-3 | Gi0/0 | 10.34.1.1 | P-Core Gi0/2 |
| PE-3 | Gi0/1 (VRF Customer_A) | 192.168.36.1 | CE3 Gi0/0 |
| PE-3 | Gi0/2 (VRF Customer_B) | 192.168.47.1 | CE4 Gi0/0 |
| CE1-CustA-Branch | Gi0/0 / Loopback0 | 192.168.12.2 / 172.16.1.1 (mask †) | PE-1 Gi0/1 |
| CE2-CustB-Branch | Gi0/0 / Loopback0 | 192.168.24.2 † / 172.16.1.1 † | PE-2 Gi0/1 |
| CE3-CustA-HQ | Gi0/0 / SSH target | 192.168.36.2 / 172.16.2.1 | PE-3 Gi0/1 |
| CE4-CustB-HQ | Gi0/0 / SSH target | 192.168.47.2 / 172.16.2.1 | PE-3 Gi0/2 |

† Appears only in the original lab notes, not in a screenshot.

### Lab environment

| Item | Value |
|---|---|
| Platform | Cisco Modeling Labs (CML) |
| Router image | IOSv (the IOSv banner is visible in Figures 19 and 20) |
| Software versions | Not shown in the screenshots |
| Provider AS | 100 (iBGP, peering between loopbacks) |
| Underlay | OSPF and LDP |
| Overlay | MP-BGP VPNv4 |
| PE-CE routing | Static |
| Customer VRFs | Customer_A (RD 100:1), Customer_B (RD 200:1) |

---

## 🔐 Design summary

| Area | Choice |
|---|---|
| Overlapping address space | Both customers use `172.16.1.0/24` and `172.16.2.0/24`, so isolation is a real test. The same destination IP must reach a different router depending on the customer. |
| Provider AS | AS 100. PE-3 peers with 2.2.2.2 and 3.3.3.3 (Figure 12). |
| Underlay IGP | OSPF between all provider routers. Area 0 comes from the notes, the area is not visible in the screenshots. |
| Label distribution | LDP with Loopback0 as the identifier (`1.1.1.1:0` on P-Core, Figure 6). |
| Customer separation | One VRF per customer. Customer_A RD 100:1 and RT 100:1 (Figure 11). Customer_B RD 200:1 (Figure 11), RT 200:1 comes from the notes. |
| Shared PE | PE-3 holds both VRFs, one per customer-facing interface. |
| BGP layout | PE-1 and PE-2 peer only with PE-3, because both customers have exactly two sites and PE-3 is in both. A third site on another PE would need a full mesh or a route reflector. |
| PE-CE routing | Static routes inside each VRF on the PE, redistributed into BGP (routes with origin `?` in Figure 13). CE routers use a default route to the PE, from the notes. |
| VRF label mode | Per-prefix (Figure 11) |
| Identity proof | SSH from the branch CEs to `172.16.2.1`, so the login prompt shows which router answered |

<details>
<summary><b>Key configuration (secrets removed)</b></summary>

These excerpts come from the original lab notes. The screenshots show the output of this configuration, not the configuration itself.

```
! ---- Underlay (all provider routers, shown for P-Core) ----
router ospf 1
 router-id 1.1.1.1
 network 1.1.1.1 0.0.0.0 area 0
 network 10.12.1.0 0.0.0.255 area 0
 network 10.23.1.0 0.0.0.255 area 0
 network 10.34.1.0 0.0.0.255 area 0
!
mpls label protocol ldp
mpls ldp router-id Loopback0 force
!
interface GigabitEthernet0/0
 mpls ip
interface GigabitEthernet0/1
 mpls ip
interface GigabitEthernet0/2
 mpls ip

! ---- Customer VRF and BGP on PE-1 ----
ip vrf Customer_A
 rd 100:1
 route-target export 100:1
 route-target import 100:1
!
interface GigabitEthernet0/1
 ip vrf forwarding Customer_A
 ip address 192.168.12.1 255.255.255.0
!
ip route vrf Customer_A 172.16.1.0 255.255.255.0 192.168.12.2
!
router bgp 100
 bgp router-id 2.2.2.2
 no bgp default ipv4-unicast
 neighbor 4.4.4.4 remote-as 100
 neighbor 4.4.4.4 update-source Loopback0
 address-family vpnv4
  neighbor 4.4.4.4 activate
  neighbor 4.4.4.4 send-community extended
 exit-address-family
 address-family ipv4 vrf Customer_A
  redistribute connected
  redistribute static
 exit-address-family

! ---- Both customers on PE-3 ----
ip vrf Customer_A
 rd 100:1
 route-target export 100:1
 route-target import 100:1
ip vrf Customer_B
 rd 200:1
 route-target export 200:1
 route-target import 200:1
!
interface GigabitEthernet0/1
 ip vrf forwarding Customer_A
 ip address 192.168.36.1 255.255.255.0
interface GigabitEthernet0/2
 ip vrf forwarding Customer_B
 ip address 192.168.47.1 255.255.255.0
!
ip route vrf Customer_A 172.16.2.0 255.255.255.0 192.168.36.2
ip route vrf Customer_B 172.16.2.0 255.255.255.0 192.168.47.2
!
router bgp 100
 bgp router-id 4.4.4.4
 no bgp default ipv4-unicast
 neighbor 2.2.2.2 remote-as 100
 neighbor 2.2.2.2 update-source Loopback0
 neighbor 3.3.3.3 remote-as 100
 neighbor 3.3.3.3 update-source Loopback0
 address-family vpnv4
  neighbor 2.2.2.2 activate
  neighbor 2.2.2.2 send-community extended
  neighbor 3.3.3.3 activate
  neighbor 3.3.3.3 send-community extended
 exit-address-family
 address-family ipv4 vrf Customer_A
  redistribute connected
  redistribute static
 exit-address-family
 address-family ipv4 vrf Customer_B
  redistribute connected
  redistribute static
 exit-address-family

! ---- Customer edge (CE1 shown) ----
interface Loopback0
 ip address 172.16.1.1 255.255.255.0
interface GigabitEthernet0/0
 ip address 192.168.12.2 255.255.255.0
ip route 0.0.0.0 0.0.0.0 192.168.12.1

! ---- SSH identity proof ----
! On CE3-CustA-HQ and CE4-CustB-HQ
ip domain name lab.local
username admin privilege 15 secret <password>
crypto key generate rsa modulus 2048
ip ssh version 2
line vty 0 4
 login local
 transport input ssh

! On CE1-CustA-Branch and CE2-CustB-Branch
ip domain name lab.local
crypto key generate rsa modulus 2048
ip ssh source-interface Loopback0
```

</details>

> **Note:** All credentials in this lab are throwaway lab values. Secrets are replaced by placeholders such as `<password>` in this README.

---

## 🧪 Evidence walkthrough

Figure numbers match the screenshot numbers (Figure 5 is `05-...png`).

### Phase 1 · Interfaces and addressing

![P-Core interfaces](images/02-pcore-ip-interface-brief.png)
*Figure 2 – P-Core: Gi0/0, Gi0/1 and Gi0/2 are up/up on 10.12.1.2, 10.23.1.2 and 10.34.1.2. Loopback0 is 1.1.1.1. Gi0/3 is unassigned and administratively down.*

![CE1 interfaces](images/03-ce1-ip-interface-brief.png)
*Figure 3 – CE1-CustA-Branch: Gi0/0 is 192.168.12.2 and Loopback0 is 172.16.1.1, both up/up.*

### Phase 2 · OSPF underlay

![OSPF neighbors](images/04-pcore-ospf-neighbors.png)
*Figure 4 – P-Core has three OSPF neighbors in FULL/BDR state: 4.4.4.4 on Gi0/2, 3.3.3.3 on Gi0/1 and 2.2.2.2 on Gi0/0.*

![PE-3 underlay routes](images/05-pe3-ip-route-underlay.png)
*Figure 5 – PE-3 routing table: 1.1.1.1, 2.2.2.2, 3.3.3.3 and the subnets 10.12.1.0/24 and 10.23.1.0/24 are learned by OSPF through 10.34.1.2 (P-Core). 4.4.4.4 is its own Loopback0.*

### Phase 3 · LDP and label switching

![LDP neighbors](images/06-pcore-ldp-neighbors.png)
*Figure 6 – P-Core has three LDP peers in Oper state (2.2.2.2, 3.3.3.3, 4.4.4.4), discovered on Gi0/0, Gi0/1 and Gi0/2. The local LDP identifier is 1.1.1.1:0.*

![MPLS interfaces](images/07-pcore-mpls-interfaces.png)
*Figure 7 – `show mpls interfaces` on P-Core: Gi0/0, Gi0/1 and Gi0/2 run LDP and are operational.*

![PE-1 label forwarding table](images/08-pe1-mpls-forwarding-table.png)
*Figure 8 – PE-1 label table: outgoing label 17 for 3.3.3.3/32 and 18 for 4.4.4.4/32 toward 10.12.1.2. Entries marked [V] (labels 21 and 22) belong to the Customer_A VRF: 192.168.12.0/24 and 172.16.1.0/24 via 192.168.12.2.*

![Ping PE-3 loopback](images/09-pe1-ping-pe3-loopback.png)
*Figure 9 – PE-1 pings 4.4.4.4 from Loopback0 (source 2.2.2.2): 5/5 replies, round trip 2/2/3 ms.*

![Traceroute with MPLS labels](images/10-pe1-traceroute-mpls-labels.png)
*Figure 10 – Traceroute from PE-1 to 4.4.4.4: hop 1 is 10.12.1.2 with `[MPLS: Label 18 Exp 0]`, hop 2 is 10.34.1.1. One probe on hop 2 shows `*`, and the trace still completes.*

### Phase 4 · VRFs and MP-BGP VPNv4

![PE-3 VRFs](images/11-pe3-vrf-detail.png)
*Figure 11 – PE-3: `Customer_A` (RD 100:1) on Gi0/1 and `Customer_B` (RD 200:1) on Gi0/2. The detail for Customer_A shows import and export route target 100:1, "Old CLI format, supports IPv4 only" and per-prefix label allocation.*

![BGP VPNv4 summary](images/12-pe3-bgp-vpnv4-summary.png)
*Figure 12 – PE-3 in AS 100 with router ID 4.4.4.4: neighbors 2.2.2.2 and 3.3.3.3 are up (about 4 hours 49 minutes), each with 2 prefixes received.*

![BGP VPNv4 table](images/13-pe3-bgp-vpnv4-table.png)
*Figure 13 – VPNv4 table on PE-3: 172.16.1.0/24 and 172.16.2.0/24 appear under RD 100:1 (Customer_A) and again under RD 200:1 (Customer_B). The branch prefixes come from 2.2.2.2 and 3.3.3.3, the HQ prefixes from the local CE next hops 192.168.36.2 and 192.168.47.2.*

### Phase 5 · Customer routing tables and PE-CE reachability

![Customer A VRF routes](images/14-pe3-vrf-customer-a-routes.png)
*Figure 14 – `show ip route vrf Customer_A` on PE-3: 172.16.1.0 and 192.168.12.0/24 by BGP via 2.2.2.2, 172.16.2.0 by static route via 192.168.36.2, and 192.168.36.0/24 connected on Gi0/1.*

![Customer B VRF routes](images/15-pe3-vrf-customer-b-routes.png)
*Figure 15 – `show ip route vrf Customer_B` on PE-3: 172.16.1.0 and 192.168.24.0/24 by BGP via 3.3.3.3, 172.16.2.0 by static route via 192.168.47.2, and 192.168.47.0/24 connected on Gi0/2. No Customer A subnet is present.*

![PE-1 VRF ping](images/16-pe1-ping-vrf-customer-a.png)
*Figure 16 – `ping vrf Customer_A 192.168.12.2` from PE-1: 5/5 replies, 1/1/2 ms.*

![PE-3 VRF ping](images/17-pe3-ping-vrf-customer-b.png)
*Figure 17 – `ping vrf Customer_B 192.168.47.2` from PE-3: 5/5 replies, 1/1/2 ms.*

### Phase 6 · VPN label stack

![CEF label stack](images/18-pe1-cef-label-stack.png)
*Figure 18 – `show ip cef vrf Customer_A 172.16.2.0 255.255.255.0 detail` on PE-1: the route is recursive via 4.4.4.4 with VPN label 22, and the next hop is 10.12.1.2 on Gi0/0 with transport label 18 (local label 20).*

### Phase 7 · Same destination IP, different customer

![CE1 SSH to CE3](images/19-ce1-ssh-ce3-hq.png)
*Figure 19 – CE1-CustA-Branch runs `ssh -v 2 -l admin 172.16.2.1`. After login the prompt is `CE3-CustA-HQ#`. The password is not visible on screen.*

![CE2 SSH to CE4](images/20-ce2-ssh-ce4-hq.png)
*Figure 20 – CE2-CustB-Branch connects to the same address 172.16.2.1 and the prompt is `CE4-CustB-HQ#`.*

### Phase 8 · Isolation and a customer-blind core

![Isolation test](images/21-ce1-isolation-failed-pings.png)
*Figure 21 – From CE1 (Customer A), `ping 192.168.47.2` and `ping 192.168.24.2` both end with 0% success (0/5). The output pattern is `U.U.U`, a mix of "unreachable" replies and timeouts.*

![P-Core routing table](images/22-pcore-no-customer-routes.png)
*Figure 22 – Full `show ip route` on P-Core: loopbacks 1.1.1.1 (connected) and 2.2.2.2, 3.3.3.3, 4.4.4.4 (OSPF), plus the three core subnets with their local addresses. No 172.16.x.x or 192.168.x.x route is present.*

---

## ✅ Test results

| # | Check | Expected | Result | Evidence |
|---|---|---|---|---|
| 1 | Core interfaces and CE1 addressing | Up/up with planned IPs | ✅ Pass | [02](images/02-pcore-ip-interface-brief.png), [03](images/03-ce1-ip-interface-brief.png) |
| 2 | OSPF adjacencies on P-Core | 3 neighbors FULL | ✅ Pass | [04](images/04-pcore-ospf-neighbors.png) |
| 3 | Provider loopbacks learned on PE-3 | 1.1.1.1, 2.2.2.2, 3.3.3.3 via OSPF | ✅ Pass | [05](images/05-pe3-ip-route-underlay.png) |
| 4 | LDP sessions and MPLS interfaces on P-Core | 3 sessions Oper, 3 interfaces operational | ✅ Pass | [06](images/06-pcore-ldp-neighbors.png), [07](images/07-pcore-mpls-interfaces.png) |
| 5 | Labels for remote loopbacks and VRF entries on PE-1 | Labels for 3.3.3.3 and 4.4.4.4, [V] entries | ✅ Pass | [08](images/08-pe1-mpls-forwarding-table.png) |
| 6 | PE-1 to PE-3 loopback reachability | 5/5 replies | ✅ Pass | [09](images/09-pe1-ping-pe3-loopback.png) |
| 7 | Label-switched path PE-1 to PE-3 | MPLS label on the core hop | ✅ Pass | [10](images/10-pe1-traceroute-mpls-labels.png) |
| 8 | Two VRFs on PE-3 with their RDs | Customer_A 100:1, Customer_B 200:1 | ✅ Pass | [11](images/11-pe3-vrf-detail.png) |
| 9 | VPNv4 sessions on PE-3 | 2 neighbors up, prefixes received | ✅ Pass | [12](images/12-pe3-bgp-vpnv4-summary.png) |
| 10 | Overlapping prefixes kept apart | Same prefix under two RDs | ✅ Pass | [13](images/13-pe3-bgp-vpnv4-table.png) |
| 11 | Per-customer routing tables on PE-3 | No cross-customer routes | ✅ Pass | [14](images/14-pe3-vrf-customer-a-routes.png), [15](images/15-pe3-vrf-customer-b-routes.png) |
| 12 | PE-CE reachability inside VRFs (PE-1 to CE1, PE-3 to CE4) | 5/5 replies | ✅ Pass | [16](images/16-pe1-ping-vrf-customer-a.png), [17](images/17-pe3-ping-vrf-customer-b.png) |
| 13 | VPN and transport label stack | Two labels on PE-1 | ✅ Pass | [18](images/18-pe1-cef-label-stack.png) |
| 14 | Same IP reaches a different site per customer | CE3 for A, CE4 for B | ✅ Pass | [19](images/19-ce1-ssh-ce3-hq.png), [20](images/20-ce2-ssh-ce4-hq.png) |
| 15 | Customer A cannot reach Customer B (from CE1) | 0% success | ✅ Pass | [21](images/21-ce1-isolation-failed-pings.png) |
| 16 | P-Core holds no customer routes | No 172.16.x.x or 192.168.x.x | ✅ Pass | [22](images/22-pcore-no-customer-routes.png) |
| 17 | BGP sessions seen from PE-1 and PE-2 | Neighbor 4.4.4.4 up | ➖ Not captured | – |
| 18 | Customer_B route targets (200:1) | Import and export 200:1 | ➖ Not captured | – |
| 19 | Customer_A routing table on PE-1 | No Customer_B routes | ➖ Not captured | – |
| 20 | PE-2 to CE2 and PE-3 to CE3 ping inside the VRF | 5/5 replies | ➖ Not captured | – |
| 21 | Customer B cannot reach Customer A (from CE2) | 0% success | ➖ Not captured | – |
| 22 | CE2, CE3 and CE4 interface output | Planned addressing | ➖ Not captured | – |
| 23 | Running configurations and BGP configuration on P-Core | Matches the design | ➖ Not captured | – |

---

## 🔍 Observations and limitations

- **Configuration is from notes.** The key configuration above comes from the original lab notes. No screenshot shows a running configuration, so the screenshots confirm the results of the design but not each configuration line.
- **Reading the `U.U.U` output.** The isolation pings in Figure 21 show `U` (an unreachable reply) mixed with `.` (a timeout). Routers rate-limit these replies, so a mixed pattern is normal. The screenshot does not show which router sent the `U`, and the Customer_A routing table on PE-1 was not captured. What the evidence does show is that PE-3's Customer_A table (Figure 14) holds no Customer B subnet.
- **Isolation tested in one direction.** Only Customer A to Customer B was captured (Figure 21). The reverse test from CE2 was not captured.
- **Core is customer-blind, by its routing table.** Figure 22 shows no customer routes on P-Core. A direct check that P-Core has no BGP or VRF configuration was not captured.
- **Labels are local.** Label 22 is PE-1's own label for 172.16.1.0/24 (Figure 8) and also the VPN label PE-1 uses to reach 172.16.2.0/24 through PE-3 (Figure 18). These are two unrelated labels from two different routers that happen to have the same number.
- **Traceroute detail.** Only hop 1 shows an MPLS label (Figure 10) and one probe on hop 2 was lost. The missing label on hop 2 fits a label that was removed before the last router, but the label operation on P-Core was not captured.
- **Legacy VRF syntax.** Figure 11 reports "Old CLI format, supports IPv4 only", which matches the `ip vrf` commands in the notes.
- **Design limits.** Single P router with no redundancy, static routing on the PE-CE links, and no encryption. Isolation comes from the provider's routing and labels, so the customer has to trust the provider.
- **BGP layout.** PE-1 and PE-2 peer only with PE-3. This works for two sites per customer and would not scale to more PEs without a full mesh or a route reflector.

---

## 🧭 Possible next steps

- Add a route reflector so new PEs need only one BGP session each.
- Replace the static PE-CE routes with eBGP or OSPF and compare the two designs.
- Add a shared-services VRF with extra route targets to practice controlled route leaking.
- Add a second P router to test failover of the label-switched path.
- Capture `show running-config` for every router so the configuration is also backed by evidence.

---

## 🎯 Skills demonstrated

`MPLS L3VPN` · `VRF` · `RD and RT` · `MP-BGP VPNv4` · `OSPF` · `LDP` · `Label stack analysis` · `Overlapping address space` · `Static PE-CE routing` · `SSH identity testing` · `Cisco CML` · `Evidence-based documentation`

---

## 📂 Repository structure

```text
mpls-l3vpn-carrier-infrastructure/
├── README.md
└── images/
    ├── 01-topology.png
    ├── 02-pcore-ip-interface-brief.png
    ├── 03-ce1-ip-interface-brief.png
    ├── 04-pcore-ospf-neighbors.png
    ├── 05-pe3-ip-route-underlay.png
    ├── 06-pcore-ldp-neighbors.png
    ├── 07-pcore-mpls-interfaces.png
    ├── 08-pe1-mpls-forwarding-table.png
    ├── 09-pe1-ping-pe3-loopback.png
    ├── 10-pe1-traceroute-mpls-labels.png
    ├── 11-pe3-vrf-detail.png
    ├── 12-pe3-bgp-vpnv4-summary.png
    ├── 13-pe3-bgp-vpnv4-table.png
    ├── 14-pe3-vrf-customer-a-routes.png
    ├── 15-pe3-vrf-customer-b-routes.png
    ├── 16-pe1-ping-vrf-customer-a.png
    ├── 17-pe3-ping-vrf-customer-b.png
    ├── 18-pe1-cef-label-stack.png
    ├── 19-ce1-ssh-ce3-hq.png
    ├── 20-ce2-ssh-ce4-hq.png
    ├── 21-ce1-isolation-failed-pings.png
    └── 22-pcore-no-customer-routes.png
```

---

<div align="center">

<sub>Built and documented by Mlungisi</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=120&section=footer" width="100%" alt="footer banner"/>

</div>
