# Enterprise CCNA Lab (Cisco Packet Tracer)

A campus LAN built in Cisco Packet Tracer 9.0.1: two Layer 3 core switches with HSRP gateways, three access switches, VLAN segmentation, trunks, an edge router with OSPF and PAT, DHCP relay, internal DNS and HTTP, a stateless ACL between user VLANs, and a wireless client on the Staff VLAN.

Everything below comes from the saved project `05-Enterprise-CCNA-Lab-final.pkt` and the captured screenshots. Items marked **Not verified** or **Not captured** were not proven, and are listed in Limitations.

## Project overview

The network serves four user groups and a server segment:

- **IT** (VLAN 10): wired PC.
- **Staff** (VLAN 20): wired PC and two wireless laptops.
- **Servers** (VLAN 30): internal DNS and HTTP server (INT-SRV).
- **WiFi** (VLAN 40): designed for wireless clients, but not in use. See Limitations.
- **Management** (VLAN 99): HSRP and management addressing only.

The edge router connects the campus to a **simulated external test network** (198.51.100.0/30). The external host and ISP router are part of the lab, not the Internet.

### Objectives
- Segment users into VLANs with 802.1Q trunks and a native VLAN of 999.
- Provide redundant default gateways with HSRP on two Layer 3 core switches.
- Route between VLANs and to the edge with OSPF Area 0.
- Serve DHCP to each VLAN through a relay, with DNS and HTTP on INT-SRV.
- Translate campus addresses to the edge's outside address with PAT.
- Restrict Staff traffic to the internal IT network with an ACL.
- Connect a wireless client through an AP using WPA2 with AES.

## Technologies used
- Cisco Packet Tracer 9.0.1
- 3560-24PS (CORE1, CORE2), 2960-24TT (ACC1, ACC2, ACC3), 2911 (EDGE-R1, ISP-R1)
- Server-PT (INT-SRV, EXT-SRV), PC-PT, Laptop-PT with Linksys-WPC300N, AccessPoint-PT
- 802.1Q trunks, VLANs, Rapid PVST
- HSRP version 2 with preempt
- OSPF Area 0 with passive user SVIs and default-information originate
- DHCP pools with `ip helper-address` relay on CORE1
- Static default route and a return route on ISP-R1
- PAT (`overload`) on EDGE-R1
- Named extended ACL, applied inbound to VLANs 20 and 40

## Topology

![Topology](cc-01-topology.png)

| Device | Model | Role |
|---|---|---|
| EDGE-R1 | 2911 | Campus edge: OSPF, default route, PAT |
| ISP-R1 | 2911 | Simulated ISP |
| CORE1, CORE2 | 3560-24PS | Layer 3 cores, SVIs, HSRP, DHCP relay (CORE1), ACL |
| ACC1, ACC2, ACC3 | 2960-24TT | Access switches |
| INT-SRV | Server-PT | DHCP, DNS, HTTP on 10.10.30.10 |
| EXT-SRV | Server-PT | Simulated external test host, 198.51.100.2 |
| PC-IT, PC-STAFF | PC-PT | Wired clients (VLAN 10, VLAN 20) |
| LAPTOP1, LAPTOP2 | Laptop-PT | Wireless clients on Staff VLAN 20 |
| AP1 | AccessPoint-PT | Wireless access point on ACC3 Fa0/2 |

Key links: EDGE-R1 Gi0/0 and Gi0/1 to CORE1 and CORE2 Gi0/1 (routed /30s); EDGE-R1 Gi0/2 to ISP-R1 Gi0/0; ISP-R1 Gi0/1 to EXT-SRV; CORE1–CORE2 on Fa0/23 (EtherChannel skipped, see below); cores to access switches on Fa0/1–3 and Gi0/1–2.

## VLAN and IP plan

| VLAN | Name | Subnet | HSRP VIP | CORE1 SVI | CORE2 SVI | DHCP scope |
|---|---|---|---|---|---|---|
| 10 | IT | 10.10.10.0/24 | 10.10.10.1 | .2 | .3 | .100–.199 |
| 20 | STAFF | 10.10.20.0/24 | 10.10.20.1 | .2 | .3 | .100–.199 |
| 30 | SERVERS | 10.10.30.0/24 | 10.10.30.1 | .2 | .3 | .100–.199 |
| 40 | WIFI | 10.10.40.0/24 | 10.10.40.1 | .2 | .3 | .100–.199 (not in use) |
| 99 | MGMT | 10.10.99.0/24 | 10.10.99.1 | .2 | .3 | none |
| 999 | NATIVE-UNUSED | none | none | none | none | none (native VLAN) |

Routed links: EDGE-R1 to CORE1 172.16.0.0/30 (.1 and .2); EDGE-R1 to CORE2 172.16.0.4/30 (.5 and .6); EDGE-R1 to ISP-R1 203.0.113.0/30 (.1 and .2); ISP-R1 to EXT-SRV 198.51.100.0/30 (.1 and .2).

## Implementation

### VLANs, trunks and STP
VLANs 10, 20, 30, 40, 99 and 999 exist on all five switches. Access ports: ACC1 Fa0/1 in VLAN 10, ACC2 Fa0/1 in VLAN 20, ACC3 Fa0/1 in VLAN 30. Trunks are 802.1Q with native VLAN 999.

![CORE1 VLAN brief](cc-02-core1-vlan-brief.png)
![CORE2 trunks](cc-03-core2-trunks.png)

Rapid PVST is used throughout. CORE1 has priority 4096 and CORE2 has 8192 on VLANs 10, 20, 30, 40 and 99. VLAN 20 converges correctly: CORE1 is the single root, and ACC3 forwards through Gi0/1.

![ACC3 STP for VLAN 20](cc-04-acc3-stp-vlan20.png)

### HSRP
CORE1 is Active (priority 110) and CORE2 is Standby (priority 100) on all five groups, with preempt. The states were consistent across repeated reads.

![CORE1 HSRP](cc-05-core1-hsrp.png)
![CORE2 HSRP](cc-06-core2-hsrp.png)

### OSPF
EDGE-R1 has two FULL neighbours (CORE1 and CORE2). The user VLAN SVIs are passive, and the routed /30s are active. EDGE-R1 originates the default route toward ISP-R1 and learns all five VLAN networks through both cores. Each core learns the other core's routed /30 and the default route from EDGE-R1.

![EDGE-R1 OSPF](cc-07-edge-r1-ospf.png)
![CORE1 OSPF and default route](cc-08-core1-ospf-default.png)

### DHCP, DNS and HTTP
INT-SRV (10.10.30.10) serves four DHCP scopes, each with DNS 10.10.30.10 and the HSRP VIP as its gateway. CORE1 relays DHCP for VLANs 10, 20 and 40 with `ip helper-address 10.10.30.10`. VLAN 30 is on INT-SRV's own segment and needs no relay. CORE2 has no relay, so there are no duplicate relays.

DNS records on INT-SRV: `intsrv.smallbiz.local` to 10.10.30.10, and `www.external.test` to 198.51.100.2. The HTTP page is Packet Tracer's Server-PT HTTP service, not Microsoft IIS.

![INT-SRV DHCP pools](cc-11-int-srv-dhcp-pools.png)
![INT-SRV DNS](cc-12-int-srv-dns.png)
![INT-SRV HTTP](cc-13-int-srv-http.png)

### NAT (PAT)
EDGE-R1 Gi0/0 and Gi0/1 are NAT inside, and Gi0/2 is outside. ACL 10 permits 10.10.0.0/16, and `ip nat inside source list 10 interface GigabitEthernet0/2 overload` translates it to the outside address.

During the PAT test before the final state, PC-IT and PC-STAFF reached EXT-SRV (198.51.100.2) with 12 translations to 203.0.113.1 observed. At capture time the translation table was empty because those entries had expired, so `cc-09` shows statistics only.

![EDGE-R1 NAT](cc-09-edge-r1-nat-state.png)

### ACL (stateless)
The `STAFF-WIFI-IN` ACL is applied inbound on VLANs 20 and 40 on both cores. In order:
1. DHCP client broadcasts, DNS and HTTP to INT-SRV, and the external test host.
2. Return traffic into VLAN 10: ICMP echo replies and TCP packets with the `established` match.
3. ICMP echo from VLAN 40 clients to their gateway 10.10.40.1.
4. Deny all other traffic to 10.10.0.0/16.
5. Permit everything else.

![CORE1 ACL](cc-10-core1-acl-staff-wifi.png)

The ACL is stateless. Its `established` match is a shortcut, not a session check, so crafted ACK or RST packets from Staff are also permitted into VLAN 10. UDP replies from Staff to IT are not covered.

### Wireless clients on Staff VLAN 20
AP1 is on ACC3 Fa0/2 in VLAN 20, with SSID `Enterprise-Staff`, broadcast on, and WPA2-PSK with AES configured in the GUI. LAPTOP1 and LAPTOP2 each have a Linksys-WPC300N adapter, and both received DHCP leases from the VLAN 20 scope with gateway 10.10.20.1 and DNS 10.10.30.10.

![LAPTOP1 wireless](cc-14-laptop1-wireless-ipconfig.png)
![LAPTOP2 wireless](cc-15-laptop2-wireless-ipconfig.png)

## Verification results

| Check | Result | Evidence |
|---|---|---|
| Topology, 15 devices, 17 links | Pass | cc-01 |
| VLANs and trunks on CORE1 and CORE2 | Pass | cc-02, cc-03 |
| VLAN 20 STP: CORE1 single root, ACC3 forwards through Gi0/1 | Pass | cc-04 |
| HSRP VLANs 10–99 stable across reads | Pass | cc-05, cc-06 |
| OSPF FULL to both cores; default route learned by cores | Pass | cc-07, cc-08 |
| DHCP leases for both laptops in 10.10.20.x, gateway 10.10.20.1, DNS 10.10.30.10 | Pass | cc-14, cc-15 |
| DNS `intsrv.smallbiz.local` from both laptops | Pass | Chat result only |
| HTTP to `intsrv.smallbiz.local` from both laptops | Pass | Chat result only |
| Laptops blocked from IT host 10.10.10.100 | Pass | cc-16 |
| PC-IT to PC-STAFF ping (IT to Staff) | Pass, earlier test | Chat result only |
| PAT to EXT-SRV from wired PCs | Pass, earlier test | Chat result only |
| Wrong-passphrase WPA2 test | **Not verified** | Not run |
| IT-to-STAFF TCP session | **Inconclusive** | Not proven |
| Laptop gateway ping in the final state | **Not verified** | Not run |

## Limitations and open items

- **EtherChannel was skipped.** CORE1–CORE2 use a single trunk (Fa0/23). The Port-channel was not built or tested.
- **VLAN 40 STP remains unresolved.** CORE1 and CORE2 disagree on the VLAN 40 root, and access switches learned the wrong paths. VLAN 40 was removed from the uplinks that caused trouble. It is unused, and wireless clients were moved to VLAN 20 instead.
- **WPA2/AES is configured, but the negative test is unverified.** The AP reports authentication and encryption values of 4 and 4, consistent with WPA2-PSK and AES, but I could not read the passphrase or confirm that a wrong one is rejected. AP1's security screen was not captured, to avoid exposing the passphrase.
- **The ACL is stateless.** The IT-to-STAFF TCP session test was inconclusive. The `established` match permits crafted return packets, and UDP replies from Staff to IT are blocked.
- **The external host is simulated.** EXT-SRV at 198.51.100.2 and ISP-R1 are part of the lab. Nothing here connects to the Internet.
- **NAT table is empty at capture time.** The translation entries had expired. The earlier PAT test is documented above, but not in the screenshot.
- **DHCP bindings are not listed.** The lab's DHCP tool returns pools but not lease records. The laptops' own leases are the evidence.
- **Captures not taken:** AP1 security screen (passphrase risk), laptop browser and `nslookup` output, EXT-SRV and ISP-R1.

## Project files
- `05-Enterprise-CCNA-Lab-final.pkt`: the final project. Open it in Packet Tracer 9.0.1.
- Screenshots: the `cc-*.png` files listed above.

## Skills demonstrated
- Campus switching design with VLANs, 802.1Q trunks and a native VLAN
- Rapid PVST root and backup-root design, and diagnosing a split VLAN
- HSRP gateway redundancy with preempt
- OSPF Area 0 with passive user SVIs and default-route origination
- DHCP relay across a Layer 3 core, with DNS and HTTP on a server
- PAT on an edge router, and the outside interface design
- Stateless ACL design and its limits
- Wireless client integration through an AP on an access VLAN
- Verifying results honestly, including unresolved faults

## Conclusion
The lab delivers segmented user networks, redundant gateways, dynamic routing to the edge, DHCP with DNS and HTTP, PAT to a simulated external host, and wireless clients on the Staff VLAN. Two items remain open: VLAN 40 STP, which is unused, and the WPA2 negative test. The stateless ACL and the skipped EtherChannel are documented limitations.
