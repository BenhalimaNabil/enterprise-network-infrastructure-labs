# Lab Index — Enterprise Network & Infrastructure Labs

Central catalogue and progress tracker for the 30 planned labs. For repository conventions, see [`README.md`](README.md).

- **Organization:** technical domain and scenario first; vendor/platform implementation second.
- **Documentation language:** English.
- **Design approach:** vendor-neutral requirements and design, followed by one or more real implementations.
- **Progress rule:** mark a lab `Completed` only after implementation, testing, and evidence capture.

## Status legend

| Status | Meaning |
|---|---|
| Not started | Work has not begun |
| In progress | Requirements, design, or implementation is being developed |
| Testing | Implementation exists and validation is underway |
| Completed | Required behavior has been tested, results documented, and evidence saved |

All labs start as `Not started`. Change a status only when the work has actually reached that stage.

## Implementation organization

Create only the folders for platforms actually used. For example:

```text
implementations/
├── huawei/ensp/
├── cisco/gns3/
└── fortinet/eve-ng/
```

This is illustrative, not a requirement to use all three. Record exact vendor, product/model or image, software version, platform, and limitations.

---

## Project 01 — Enterprise Switching

**Goal:** Design, configure, and troubleshoot reliable Layer 2 switching and campus access/distribution functions.

| ID | Lab | Main topics | Suggested validation | Status |
|---|---|---|---|---|
| 01 | VLAN creation and access-port assignment | VLANs, access ports, port membership | Verify VLAN database and host separation | Not started |
| 02 | Trunk links between switches | 802.1Q trunking, allowed VLANs, native VLAN/PVID concepts | Verify VLAN propagation and trunk behavior | Not started |
| 03 | Inter-VLAN routing | VLAN gateways, router-on-a-stick, Layer 3 switching | Test permitted communication between VLANs | Not started |
| 04 | STP/RSTP loop prevention | Root bridge, port roles/states, loop prevention | Add redundant Layer 2 links and verify loop prevention | Not started |
| 05 | Link aggregation | LAG, LACP, EtherChannel/Eth-Trunk concepts | Verify bundled links and member-link failure behavior | Not started |

## Project 02 — Enterprise Routing

**Goal:** Connect LANs and sites using static, dynamic, and resilient routing.

| ID | Lab | Main topics | Suggested validation | Status |
|---|---|---|---|---|
| 06 | Static and default routing | Static routes, default route, next hop | Verify reachability and routing-table entries | Not started |
| 07 | OSPF single-area deployment | OSPF, router IDs, area 0, neighbor adjacency | Verify neighbor state and learned routes | Not started |
| 08 | OSPF multi-area design | Backbone/non-backbone areas, ABRs, inter-area routes | Verify inter-area route learning and path selection | Not started |
| 09 | BGP fundamentals | eBGP, peer relationships, prefix advertisement/filtering | Verify peer state and advertised/received prefixes | Not started |
| 10 | Gateway redundancy | VRRP/HSRP and virtual gateway concepts | Test gateway reachability and controlled failover | Not started |

## Project 03 — Network Security

**Goal:** Apply network access controls, segmentation, and perimeter-security principles.

| ID | Lab | Main topics | Suggested validation | Status |
|---|---|---|---|---|
| 11 | ACL-based traffic filtering | Standard/extended or vendor-equivalent ACLs, rule order | Verify allowed and denied traffic | Not started |
| 12 | Network segmentation | User, server, management, and guest zones/VLANs | Verify only explicitly permitted inter-segment traffic succeeds | Not started |
| 13 | NAT at the network edge | Source NAT, destination NAT, PAT where supported | Verify translations and controlled test-network connectivity | Not started |
| 14 | DMZ architecture | Security zones, public-facing services, internal separation, firewall policy | Verify permitted and blocked traffic paths | Not started |

## Project 04 — Enterprise WAN

**Goal:** Design resilient connectivity between headquarters, branch sites, and service-provider networks.

| ID | Lab | Main topics | Suggested validation | Status |
|---|---|---|---|---|
| 15 | Two-site enterprise WAN | HQ/branch topology, WAN addressing, routing | Verify end-to-end reachability between site networks | Not started |
| 16 | Dual-WAN and route failover | Primary/backup paths, route preference, tracking/failover | Disable primary path and verify recovery over backup | Not started |
| 17 | Enterprise-to-ISP BGP scenario | Enterprise edge, ISP peering, prefix advertisement/filtering | Verify peer state and reachability to approved test prefixes | Not started |

## Project 05 — Windows Enterprise Infrastructure

**Goal:** Deploy and support identity, name-resolution, addressing, and endpoint administration services.

These labs require Windows Server and client environments; a network simulator alone does not provide the full server environment.

| ID | Lab | Main topics | Suggested validation | Status |
|---|---|---|---|---|
| 18 | Active Directory domain deployment | Domain Controller, domain join, users, groups, OUs | Join a client and authenticate a test user | Not started |
| 19 | DNS and DHCP services | DNS records, DHCP scopes, leases, name resolution | Verify client addressing and configured name resolution | Not started |
| 20 | Group Policy and shared-folder permissions | GPO, NTFS/share permissions, least privilege | Verify policy application and test-account access | Not started |
| 21 | PowerShell administration basics | User/computer inventory, service checks, repeatable administration | Execute scripts and document output | Not started |

## Project 06 — NOC Monitoring & Operations

**Goal:** Build operational visibility and practise monitoring, alerting, and incident handling.

These labs may require a Linux VM, monitoring software, and SNMP/Syslog support from the selected devices.

| ID | Lab | Main topics | Suggested validation | Status |
|---|---|---|---|---|
| 22 | SNMP monitoring fundamentals | SNMP versions, polling, management interfaces, MIB concepts | Confirm that a monitoring system collects device metrics | Not started |
| 23 | Syslog and centralized event logging | Syslog transport, severity, timestamps, event investigation | Generate a controlled event and confirm log reception | Not started |
| 24 | Monitoring alerts and incident report | Availability checks, thresholds, alert lifecycle, incident documentation | Trigger an alert and document detection through resolution | Not started |

## Project 07 — Data Center Networking

**Goal:** Understand network architecture and connectivity for compute, storage, backup, and service continuity.

Full hypervisors, storage arrays, and backup appliances require separate software, images, licenses, or hardware. Clearly distinguish simulated network components from external integrations or design-only work.

| ID | Lab | Main topics | Suggested validation | Status |
|---|---|---|---|---|
| 25 | Small data-center network architecture | Core/aggregation/access, server VLANs, management and OOB networks | Validate topology, segmentation, and routing | Not started |
| 26 | Storage networking concepts | NAS vs SAN, iSCSI, storage VLANs, path separation, MTU | Verify available network paths; document storage-side tests separately | Not started |
| 27 | Backup and disaster-recovery network design | Backup traffic separation, replication links, recovery site, RPO/RTO | Test available connectivity and document recovery assumptions | Not started |

## Project 08 — Troubleshooting & Automation

**Goal:** Apply a repeatable troubleshooting method and automate basic network-administration tasks.

| ID | Lab | Main topics | Suggested validation | Status |
|---|---|---|---|---|
| 28 | Structured network troubleshooting | Layered diagnosis, interface/VLAN/routing checks, fault isolation | Introduce a controlled fault, find root cause, document fix | Not started |
| 29 | Device configuration backup and inventory | Configuration export, inventory, backup and versioning | Produce and verify sanitized backups and inventory | Not started |
| 30 | Python network inventory and configuration analysis | Python, CSV/JSON, parsing, basic automation workflow | Run script on sample lab data and document output | Not started |

---

## Standard folder structure for an individual lab

```text
<lab-name>/
├── README.md
├── requirements/
│   └── network-requirements.md
├── design/
│   ├── logical-topology.drawio
│   ├── logical-topology.png
│   ├── ip-addressing-plan.md
│   └── design-decisions.md
├── implementations/
│   └── <vendor-or-technology>/
│       └── <platform-or-tool>/
│           ├── project-files/
│           ├── configurations/
│           └── evidence/
├── validation/
│   ├── test-plan.md
│   └── test-results.md
└── troubleshooting/
    └── troubleshooting-report.md
```

A Windows Server lab may use `implementations/microsoft/hyper-v/`; a Python lab may use `implementations/python/local/`. A design-only lab may not need a simulator folder.

## Minimum content for each lab README

1. **Objective** — what the lab demonstrates.
2. **Scenario and requirements** — fictional business need and expected behavior.
3. **Design** — topology, device roles, addressing, and design decisions.
4. **Implementation matrix** — vendor, product/model or image, version, platform, and status.
5. **Configuration** — important commands/settings and explanations.
6. **Validation** — tests performed and actual results.
7. **Troubleshooting** — faults, diagnosis, and resolution.
8. **Limitations and lessons learned** — unsupported features and key takeaways.

## Progress summary

Update this table whenever a lab status changes.

| Status | Count |
|---|---:|
| Completed | 0 |
| Testing | 0 |
| In progress | 0 |
| Not started | 30 |
| **Total planned** | **30** |

## Integrity rules

- Do not claim a vendor implementation unless you actually built and tested it.
- Do not claim production experience based on simulated labs.
- Do not mark a lab complete based only on configuration text.
- Use legal software images and licenses.
- Sanitize credentials and sensitive configuration data before publishing.
- Record tool limitations rather than hiding them.
