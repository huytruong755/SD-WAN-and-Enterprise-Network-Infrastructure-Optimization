# Study of SD-WAN and Enterprise Network Infrastructure Optimization

Course project for **Network Design** (course code 010112304403, class CN2302C) at the Institute of Information Technology and Electrical–Electronic Engineering, Ho Chi Minh City University of Transport (UTH).

- **Supervisor:** Phan Thị Hồng Nhung
- **Team:** Group C (6 members)
- **Submitted:** 6 October 2026
- **Report language:** Vietnamese

## Overview

This project studies SD-WAN (Software-Defined Wide Area Network) as a modern WAN technology and examines how it can optimize enterprise network infrastructure. The report compares SD-WAN with traditional WAN technologies, explains the Cisco SD-WAN architecture, and reviews its benefits, limitations, applications, and future trends.

Research methods: documentary research, analysis and synthesis, and comparison.

## Report Summary

| Chapter | Content |
| --- | --- |
| 1. WAN overview and trends | WAN concept; traditional technologies (Leased Line, Frame Relay, MPLS, VPN) and their limitations; why enterprises need to change; trends such as SD-WAN, Cloud WAN, 5G, SASE, automation and AI in network management |
| 2. SD-WAN technology | SD-WAN concept and four-plane architecture; components (vBond, vManage, vSmart, vEdge/cEdge, vAnalytics, Cloud onRamp); Cloud and On-Premises deployment; operating principle; key features; benefits and limitations of Cisco SD-WAN |
| 3. Infrastructure optimization | Traditional hub-and-spoke model and common problems; optimization of cost, performance, management, security, scalability, and cloud integration; SD-WAN vs MPLS comparison |
| 4. Trends and applications | Solutions from Cisco, Fortinet, VMware, and Juniper; use cases in banking, retail, education, and healthcare; SD-WAN with cloud and SASE; future trends (AI networking, Zero Trust, Cloud WAN) |

## Network Design: IP Addressing Plan

The design uses five VLANs across the headquarters (HQ) and the branch office (BO). Each network is a /24, as shown by the usable ranges and broadcast addresses.

| Network | Network Address | Usable IP Range | Broadcast | Gateway |
| --- | --- | --- | --- | --- |
| VLAN 10 - Admin HQ | 172.16.0.0 | 172.16.0.1 → 172.16.0.254 | 172.16.0.255 | 172.16.0.1 |
| VLAN 20 - Engineering HQ | 172.16.1.0 | 172.16.1.1 → 172.16.1.254 | 172.16.1.255 | 172.16.1.1 |
| VLAN 30 - Guest HQ | 172.16.2.0 | 172.16.2.1 → 172.16.2.254 | 172.16.2.255 | 172.16.2.1 |
| VLAN 40 - Staff BO | 172.16.3.0 | 172.16.3.1 → 172.16.3.254 | 172.16.3.255 | 172.16.3.1 |
| VLAN 50 - Guest BO | 172.16.4.0 | 172.16.4.1 → 172.16.4.254 | 172.16.4.255 | 172.16.4.1 |

**Basic configuration:** applied to all devices. The password for all devices is `UTH@123` (lab use only).

## Repository Structure

```
.
├── docs/
│   └── GroupC_SD-WAN.docx            # Final report (Vietnamese)
├── design/
│   └── DesignNormalInterface.docx    # IP addressing plan
└── README.md
```

## Team

Group C, Network Design course:

- Trương Quang Huy
- Nguyễn Nhật Trường
- Nguyễn Tấn Quang
- Mai Lê Minh Trình
- Thời Trường Vũ
- Nguyễn Nhật Khánh
