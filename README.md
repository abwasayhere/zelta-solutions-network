# Zelta Solutions — Enterprise Network Design

A complete enterprise network designed and simulated in Cisco Packet Tracer for a fictional company with **5 buildings, 8 departments and 12 VLANs** on the 172.16.0.0/16 address space.

## Design highlights

- **Core layer** — inter-VLAN routing on the core switch, EtherChannel uplinks, STP for loop prevention.
- **Routing** — OSPF backbone with RIPv2 on the Security segment and RIP↔OSPF redistribution on the core.
- **Services** — centralised DHCP, DNS, Web, FTP, Mail and NTP servers.
- **Security** — five ACL policies (e.g. HR cannot reach Finance, guests get internet only, CCTV is isolated from the internet), port security, device hardening, ASA firewall, dual ISP (primary + backup).
- **Wireless** — standalone access points with 3 SSIDs.
- **Extras** — CCTV segment (30 cameras planned) and a full IP/VLAN plan with VLSM.

## Testing

13 test cases executed: **12 PASS**. One test (SSH) is not supported by Packet Tracer 8.2.1 — RSA key generation is unavailable — and this limitation is documented honestly in the project report.

## Budget

Full equipment budget prepared: PKR 7,931,000.

*Course project — Computer Communication & Networks Lab, Bahria University Lahore. Team of 3.*
