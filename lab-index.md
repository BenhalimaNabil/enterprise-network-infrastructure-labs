# Lab Index — Huawei Enterprise Network Labs

This file is the central catalogue and progress tracker for the 30 labs in this repository. The main project overview is in [`README.md`](README.md).

**Platform:** Huawei eNSP (free edition)  
**Documentation language:** English  
**Progress rule:** mark a lab `Completed` only after its tests have been executed and evidence has been saved.

## Status legend

| Status | Meaning |
|---|---|
| Not started | No implementation work has begun |
| In progress | Topology, configuration, or documentation is being built |
| Testing | Configuration is in place and validation is underway |
| Completed | Tests passed or expected behavior was demonstrated, and evidence is documented |

All labs start as **Not started**. Update the status only when the corresponding work has actually been done.

---

## Project 1 — Enterprise Switching

**Goal:** Build a reliable Layer 2 access and distribution network.

| ID | Lab | Main topics | Suggested validation | Status |
|---|---|---|---|---|
| 01 | VLAN creation and access-port assignment | VLANs, access ports, port membership | Verify VLAN table and host separation | Not started |
| 02 | Trunk links between switches | 802.1Q trunking, allowed VLANs, native/PVID concepts | Verify VLAN propagation across switches | Not started |
| 03 | Inter-VLAN routing | VLAN gateways, subinterfaces or Layer 3 switching where supported | Ping between permitted VLANs; verify gateway behavior | Not started |
| 04 | STP/RSTP loop prevention | Spanning Tree, root bridge, port roles/states | Create a redundant Layer 2 path and verify loop prevention | Not started |
| 05 | Link aggregation | Eth-Trunk, LACP where supported, redundancy and bandwidth | Verify member links and behavior after a member-link failure | Not started |

## Project 2 — Enterprise Routing

**Goal:** Connect multiple LANs and sites using dynamic and resilient routing.

| ID | Lab | Main topics | Suggested validation | Status |
|---|---|---|---|---|
| 06 | Static and default routing | Static routes, default route, next hop | Verify reachability and route-table entries | Not started |
| 07 | OSPF single-area deployment | OSPF, router IDs, areas, neighbor adjacency | Verify neighbors and learned routes | Not started |
| 08 | OSPF multi-area design | Area 0, non-backbone areas, route summarization concepts | Verify inter-area route learning | Not started |
| 09 | BGP fundamentals | eBGP, peer relationships, prefix advertisement | Verify BGP peer state and advertised/received routes | Not started |
| 10 | Gateway redundancy | VRRP and virtual gateway behavior | Test gateway reachability and failover after a controlled failure | Not started |

## Project 3 — Network Security

**Goal:** Apply basic network access controls and perimeter-security concepts.

| ID | Lab | Main topics | Suggested validation | Status |
|---|---|---|---|---|
| 11 | ACL-based traffic filtering | Basic/advanced ACL concepts, rule order | Verify allowed and denied traffic | Not started |
| 12 | Network segmentation | User, server, management, and guest segments | Verify that only explicitly permitted inter-segment traffic works | Not started |
| 13 | NAT at the network edge | Source NAT and address translation concepts | Verify translated traffic and connectivity to an external test network | Not started |
| 14 | DMZ architecture | Public-facing services, internal network separation, policy design | Verify permitted paths and blocked paths between zones | Not started |

## Project 4 — Enterprise WAN and Multi-Site Connectivity

**Goal:** Design connectivity between headquarters, a branch, and an external network.

| ID | Lab | Main topics | Suggested validation | Status |
|---|---|---|---|---|
| 15 | Two-site enterprise WAN | HQ/branch topology, WAN addressing, routing | Verify end-to-end reachability between site subnets | Not started |
| 16 | Dual-WAN or route-failover scenario | Primary/backup path, route preference, failover concepts | Disable the primary path and verify recovery through the backup | Not started |
| 17 | Enterprise-to-ISP BGP scenario | Enterprise edge, ISP peer, route advertisement and filtering concepts | Verify peer state and reachability to approved test prefixes | Not started |

## Project 5 — Windows Enterprise Infrastructure

**Goal:** Complement network knowledge with common services found in business networks.

These labs require Windows Server virtual machines; eNSP alone does not provide a full Windows Server environment.

| ID | Lab | Main topics | Suggested validation | Status |
|---|---|---|---|---|
| 18 | Active Directory domain deployment | Domain Controller, domain join, users and groups | Join a client and authenticate a test user | Not started |
| 19 | DNS and DHCP services | Name resolution, scopes, leases, DNS records | Verify address assignment and name resolution | Not started |
| 20 | Group Policy and shared-folder permissions | GPO, NTFS/share permissions, least privilege | Verify policy application and access rights | Not started |
| 21 | PowerShell administration basics | User/computer inventory, service checks, repeatable administration | Run scripts and document sample output | Not started |

## Project 6 — NOC Monitoring and Operations

**Goal:** Practise visibility, alerting, and incident-oriented troubleshooting.

These labs may require a Linux VM and monitoring software such as Zabbix. Integration depends on device support and the available eNSP environment.

| ID | Lab | Main topics | Suggested validation | Status |
|---|---|---|---|---|
| 22 | SNMP monitoring fundamentals | SNMP concepts, management interface, device polling | Confirm that a monitoring host can collect device data | Not started |
| 23 | Syslog and centralized event logging | Syslog, severity levels, event investigation | Generate a controlled event and confirm log reception | Not started |
| 24 | Monitoring alerts and incident report | Availability checks, thresholds, alert lifecycle | Trigger a controlled alert and document incident handling | Not started |

## Project 7 — Data Center Networking and Resilience

**Goal:** Understand network design around compute, storage, and service continuity.

These are architecture and integration exercises. Full storage arrays, backup appliances, and hypervisors are not emulated by eNSP itself; use separate software or clearly label design-only portions.

| ID | Lab | Main topics | Suggested validation | Status |
|---|---|---|---|---|
| 25 | Small data-center network architecture | Core/distribution/access concepts, server VLANs, management network | Validate the network topology and traffic separation in eNSP | Not started |
| 26 | Storage-network concepts | NAS vs SAN, iSCSI, storage VLAN, path separation | Document the design; test only the network connectivity available in the lab | Not started |
| 27 | Backup and disaster-recovery network design | Backup traffic separation, replication link, recovery-site connectivity | Verify reachability and document bandwidth/security considerations | Not started |

## Project 8 — Troubleshooting and Network Automation

**Goal:** Demonstrate a repeatable troubleshooting method and introductory automation.

| ID | Lab | Main topics | Suggested validation | Status |
|---|---|---|---|---|
| 28 | Structured network troubleshooting | Layered diagnosis, interface/VLAN/routing checks, fault isolation | Introduce a fault, identify its cause, and record the fix | Not started |
| 29 | Device configuration backup and inventory | Configuration export, inventory fields, backup procedure | Produce and verify a dated configuration backup and inventory | Not started |
| 30 | Python network-inventory or configuration analysis | Python, text/CSV/JSON processing, basic network operations workflow | Run the script against sample lab data and document output | Not started |

---

## Recommended folder convention for each lab

```text
labs/
└── 01-vlan-creation/
    ├── README.md
    ├── topology/
    │   ├── topology.png
    │   └── project-file
    ├── configurations/
    │   ├── switch-01.txt
    │   └── switch-02.txt
    ├── evidence/
    │   ├── vlan-table.png
    │   └── connectivity-test.png
    └── tests.md
```

Use the actual native extension produced by your installed eNSP version for the project file. Do not rename a file to an extension it does not use.

## Minimum content for every lab README

1. **Objective** — what the lab demonstrates.
2. **Scenario / requirements** — the fictional business need and expected behavior.
3. **Topology** — diagram, device roles, and links.
4. **IP addressing** — subnets, gateways, and interface assignments.
5. **Configuration** — commands and important explanations.
6. **Validation** — tests performed and their actual results.
7. **Troubleshooting** — faults encountered, diagnosis, and resolution.
8. **Limitations and lessons learned** — what the lab does not demonstrate and what you learned.

## Progress summary

Update this summary when you change statuses.

| Status | Count |
|---|---:|
| Completed | 0 |
| Testing | 0 |
| In progress | 0 |
| Not started | 30 |
| **Total** | **30** |
