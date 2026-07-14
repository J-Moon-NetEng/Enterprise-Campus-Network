# High-Availability Enterprise Campus Architecture

* **Console / VTY Password:** `cisco`
* 
* **Enable Password:** `cisco`
* 
* **Firewall DOES NOT have a password. Simply press enter


## Project Overview
This project is a deployment of a secure, multi-tier enterprise campus network using Cisco infrastructure. The objective of this lab was to implement end-to-end routing, Layer 2/3 gateway redundancy, and secure perimeter zone segmentation based on industry-standard architectural blueprints.

### The 3-Pillar Space-Saving Framework
* **Pillar 1: Core Infrastructure & High Availability** (LACP, HSRP, OSPF, VLANs)
* **Pillar 2: Perimeter Security & Edge Isolation** (Firewall Zones, DMZ)
* **Pillar 3: Enterprise Edge Services** (DHCP, DNS, WLC, VoIP)

## Core Technologies Implemented
* **Gateway Redundancy:** HSRP (Hot Standby Router Protocol) configured across core multilayer switches to provide default gateway failover.
* **Link Aggregation:** LACP (Link Aggregation Control Protocol) EtherChannel configurations to maximize inter-switch bandwidth and provide link-level redundancy.
* **Routing & ISP Failover:** OSPF dynamic routing combined with dual-homed edge ISP paths.
* **Security Segmentation:** Dedicated Zone-Based Firewall policies creating an isolated DMZ for public-facing servers.
* **Network Services:** Integrated DHCP scopes for endpoint automated provisioning, including dedicated Voice VLAN configurations for Cisco IP Phones.

## Network Topology
<img width="766" height="731" alt="Screenshot 2026-06-23 160259" src="https://github.com/user-attachments/assets/e0554b3f-c32d-4316-bc26-fbb174002c5d" />
<img width="2491" height="1733" alt="Lab" src="https://github.com/user-attachments/assets/13f4d623-3dd2-4402-9bbe-c1c3f37cd398" />

## System Verification & Outputs

### 1. High Availability & Link Redundancy (Core Switches)
The core infrastructure utilizes LACP for EtherChannel bundling and HSRP for gateway redundancy. HSRP is intentionally configured to load-balance traffic across the core, with Core Switch 1 acting as primary for VLANs 10/20, and Core Switch 2 acting as primary for VLANs 50/90.


CSW1#show etherchannel summary
Group  Port-channel  Protocol    Ports
------+------------+-----------+-----------------------------------------------
1      Po1(SU)        LACP        Gig1/0/8(P) Gig1/0/10(P) Gig1/0/11(P)

CSW1#show standby brief
Interface   Grp  Prio State    Active          Standby         Virtual IP
Vl10        10   100  Active   local           192.168.10.3    192.168.10.1
Vl20        20   100  Active   local           172.16.0.2      172.16.0.1
Vl50        50   100  Standby  10.20.0.3       local           10.20.0.1
Vl90        90   100  Standby  10.11.11.35     local           10.11.11.33

CSW2#show standby brief
Interface   Grp  Prio State    Active          Standby         Virtual IP
Vl10        10   100  Standby  192.168.10.2    local           192.168.10.1
Vl20        20   100  Standby  172.16.0.3      local           172.16.0.1
Vl50        50   100  Active   local           10.20.0.2       10.20.0.1
Vl90        90   100  Active   local           10.11.11.34     10.11.11.33

2. Core Routing Table & OSPF Convergence
Core Switch 1 has established full adjacencies with the perimeter security boundary and successfully learned all internal and external network routes via OSPF.

Plaintext
CSW1#show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
1.1.8.8           1   FULL/DR         00:00:36    10.2.2.2        GigabitEthernet1/0/1
1.1.2.2           1   FULL/DR         00:00:36    10.20.0.3       Vlan50
1.1.2.2           1   FULL/DR         00:00:36    192.168.10.2    Vlan10

CSW1#show ip route
Gateway of last resort is not set

O    8.0.0.0/8 [110/4] via 10.2.2.2, 01:03:25, GigabitEthernet1/0/1
C    10.2.2.0/30 is directly connected, GigabitEthernet1/0/1
C    10.2.2.4/30 is directly connected, GigabitEthernet1/0/9
O    10.11.11.0/27 [110/2] via 10.2.2.2, 01:03:25, GigabitEthernet1/0/1
C    10.11.11.32/27 is directly connected, Vlan90
C    10.20.0.0/16 is directly connected, Vlan50
C    172.16.0.0/16 is directly connected, Vlan20
C    192.168.10.0/24 is directly connected, Vlan10

3. Firewall Security Zones & NAT Policies
The perimeter Cisco ASA firewall segments the corporate network into explicit security domains (Inside, Outside, DMZ) and handles dynamic interface NAT overload policies for internet bound traffic.

Plaintext
FW1#show run | section nameif
interface GigabitEthernet1/1
 nameif OUTSIDE1
 security-level 0
 ip address 105.100.50.2 255.255.255.252
!
interface GigabitEthernet1/3
 nameif INSIDE1
 security-level 100
 ip address 10.2.2.2 255.255.255.252
!
interface GigabitEthernet1/5
 nameif DMZ
 security-level 70
 ip address 10.11.11.1 255.255.255.224

! --- Outbound NAT Translation Example ---
object network INSIDE1-OUTSIDE1
 subnet 172.16.0.0 255.255.0.0
 nat (INSIDE1,OUTSIDE1) dynamic interface
4. Telephony & VoIP Registration
The Cisco Voice Gateway automatically provisions IP addresses and handles SCCP registrations for corporate endpoints via a centralized DHCP option 150 pool.

Plaintext
Voice-SW#show run
ip dhcp pool VOIP-POOL
 network 172.30.0.0 255.255.0.0
 default-router 172.30.0.1
 option 150 ip 172.30.0.1
!
telephony-service
 max-ephones 30
 max-dn 30
 ip source-address 172.30.0.1 port 2000
 auto assign 1 to 30

Voice-SW#show ephones
ephone-1 Mac:0002.4A27.4568 TCP socket:[1] activeLine:0 REGISTERED in SCCP ver 12
IP:172.30.0.11 1025 7960   button 1: dn 1  number 401 IDLE

ephone-2 Mac:000A.F34B.95A8 TCP socket:[1] activeLine:0 REGISTERED in SCCP ver 12
IP:172.30.0.8 1025 7960    button 1: dn 2  number 402 IDLE 

Design blueprint based on Gurutech Solutions Advanced Enterprise Project #13.
