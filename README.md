# Enterprise Network & Infrastructure Labs

A multi-vendor portfolio documenting the design, implementation, validation, and troubleshooting of enterprise network and IT infrastructure scenarios.

This repository is organized by **technical domain and engineering problem**, not by vendor or simulator. A lab defines one logical scenario; its implementation may use Huawei, Cisco, Juniper, Fortinet, Microsoft, Linux, or another suitable technology.

## Portfolio objectives

- Design and document enterprise LAN, WAN, security, and data-center architectures.
- Practise multi-vendor networking across Huawei VRP, Cisco IOS/IOS-XE, Juniper Junos, Fortinet FortiGate, where suitable images, software, and licenses are available.
- Integrate Windows Server, Linux, monitoring, virtualization, storage, backup, and automation.
- Demonstrate a repeatable engineering workflow: requirements, design, implementation, validation, troubleshooting, and documentation.
- Build evidence relevant to Network Administrator, Network Analyst, Network Support, NOC, and IT Infrastructure roles.

## Organization principle

1. **Project** — a technical domain (for example, Enterprise Switching).
2. **Lab** — a specific technical scenario or problem.
3. **Design** — shared requirements, topology, addressing, and design decisions.
4. **Implementation** — realization using a vendor, platform, or tool.
5. **Validation** — tests and evidence collected from the implementation.
6. **Troubleshooting** — faults, diagnosis, corrective actions, and lessons learned.

The lab is not tied to eNSP, Packet Tracer, GNS3, EVE-NG, or any single tool. Select the platform that can demonstrate the required behavior. Add a second vendor implementation only when it provides meaningful comparison or demonstrates a relevant multi-vendor skill.

## Repository structure

```text
enterprise-network-infrastructure-labs/
├── README.md
├── lab-index.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── portfolio-overview.md
│   ├── engineering-standards.md
│   ├── ip-addressing-standards.md
│   ├── vendor-and-platform-matrix.md
│   └── documentation-standard.md
├── templates/
│   └── lab-template/
│       ├── README.md
│       ├── requirements/
│       ├── design/
│       ├── implementations/
│       ├── validation/
│       └── troubleshooting/
├── projects/
│   ├── 01-enterprise-switching/
│   ├── 02-enterprise-routing/
│   ├── 03-network-security/
│   ├── 04-enterprise-wan/
│   ├── 05-windows-enterprise-infrastructure/
│   ├── 06-noc-monitoring-operations/
│   ├── 07-data-center-networking/
│   └── 08-troubleshooting-automation/
└── assets/
    ├── diagrams/
    └── images/
```

Each project contains a project-level `README.md` and a `labs/` directory. Each lab contains one shared design and one or more implementation folders.

### Example structure for one lab

```text
07-ospf-single-area/
├── README.md
├── requirements/
│   └── network-requirements.md
├── design/
│   ├── logical-topology.drawio
│   ├── logical-topology.png
│   ├── ip-addressing-plan.md
│   └── design-decisions.md
├── implementations/
│   ├── huawei/
│   │   └── ensp/
│   │       ├── project-files/
│   │       ├── configurations/
│   │       └── evidence/
│   ├── cisco/
│   │   └── packet-tracer/
│   │       ├── project-files/
│   │       ├── configurations/
│   │       └── evidence/
│   └── juniper/
│       └── gns3/
│           ├── project-files/
│           ├── configurations/
│           └── evidence/
├── validation/
│   ├── test-plan.md
│   └── test-results.md
└── troubleshooting/
    └── troubleshooting-report.md
```

This is illustrative. **Create only implementation folders that contain work you have actually performed.** Preserve the native extension of each simulator's project files.

## Projects

The 30 planned labs are listed in [`lab-index.md`](lab-index.md).

| # | Project | Planned labs |
|---|---|---:|
| 01 | Enterprise Switching | 5 |
| 02 | Enterprise Routing | 5 |
| 03 | Network Security | 4 |
| 04 | Enterprise WAN | 3 |
| 05 | Windows Enterprise Infrastructure | 4 |
| 06 | NOC Monitoring & Operations | 3 |
| 07 | Data Center Networking | 3 |
| 08 | Troubleshooting & Automation | 3 |
| | **Total** | **30** |

## Possible vendors and platforms

- **Networking:** Huawei VRP, Cisco IOS/IOS-XE, Juniper Junos.
- **Network security:** Fortinet FortiGate and other suitable firewall platforms.
- **Simulation/emulation:** Huawei eNSP, Cisco Packet Tracer, GNS3, EVE-NG, or other supported environments.
- **Systems:** Windows Server, Linux, Hyper-V, and other virtualization platforms.
- **Monitoring:** Zabbix, SNMP, Syslog, Wireshark, and related tools.
- **Automation:** Python, Ansible, Netmiko, PowerShell, and Git.

This is a list of possible technologies, not a claim that every tool is installed or used. Record the exact vendor, product/model or image, software version, simulator, and limitations in each implementation.

Use vendor software and images only where you have the right to use them. A simulator does not automatically grant permission to use proprietary images or licenses.

## Standard workflow

1. Define the fictional business and technical requirements.
2. Design the topology, addressing plan, and rationale.
3. Select a suitable vendor and implementation platform.
4. Configure the devices or services and save the native project and configurations.
5. Execute the planned tests and record actual results.
6. Troubleshoot relevant failure modes and document diagnosis and fixes.
7. Optionally reproduce the scenario on another vendor when comparison adds value.
8. Record limitations and lessons learned.

## Status and evidence policy

Use these statuses in `lab-index.md`: `Not started`, `In progress`, `Testing`, and `Completed`.

A lab is **Completed** only when the implementation has been run, required behavior has been verified, and evidence has been saved. Configuration text alone is not sufficient.

Distinguish between:
- **Designed** — requirements and architecture documented.
- **Configured** — configuration entered or applied.
- **Tested** — planned tests executed.
- **Verified** — results reviewed and evidence saved.

Evidence can include topology diagrams, native project files, sanitized configurations, CLI outputs, logs, routing tables, protocol-neighbor states, ping/traceroute results, failover tests, screenshots, and troubleshooting reports.

Do not publish passwords, private keys, tokens, confidential employer information, or sensitive configurations. Use fictional organizations, names, and addressing.

## Documentation language

Documentation is written in English to make the portfolio accessible to Canadian and international employers. Keep it concise, technically accurate, and supported by test evidence.

## Scope and limitations

This is a learning and simulation portfolio, not evidence of production deployment. Do not present simulated work as production experience or claim expertise with a vendor/product unless you have genuinely used it.

Some scenarios require separate virtual machines, network images, licenses, or hardware beyond a network simulator. Identify external dependencies clearly. If a feature cannot be simulated, document it as a design exercise rather than claiming it was implemented and tested.
