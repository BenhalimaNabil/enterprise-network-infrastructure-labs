# Huawei Enterprise Network Labs

A hands-on networking portfolio built with **Huawei eNSP**. This repository documents practical enterprise-network scenarios, from Layer 2 switching and routing to network security, WAN connectivity, monitoring, data-center networking, and automation.

The goal is to demonstrate a structured engineering approach: understand requirements, design a topology, configure devices, validate connectivity and behavior, troubleshoot failures, and document the results.

> **Lab environment:** Huawei eNSP (free edition). The exact devices and features available depend on the eNSP version and installed device images. Labs are adapted to the capabilities of the local environment.

## Portfolio objectives

- Build and document enterprise network topologies using Huawei networking concepts and VRP CLI.
- Practise VLANs, STP, link aggregation, inter-VLAN routing, OSPF, BGP, VRRP, ACLs, NAT, and WAN connectivity where supported.
- Develop repeatable troubleshooting and validation procedures.
- Keep configurations, diagrams, test evidence, and lessons learned together.
- Create a portfolio that can be reviewed by network-administration and network-support hiring teams.

## Repository structure

```text
.
├── README.md
├── lab-index.md
├── docs/
│   ├── architecture.md
│   ├── ip-addressing-plan.md
│   └── design-decisions.md
├── labs/
│   ├── 01-vlan-and-access-switching/
│   ├── 02-trunk-and-inter-vlan-routing/
│   └── ...
└── screenshots/
```

Each lab should contain its own `README.md`, topology export or screenshot, device configurations, and test results.

## Lab catalogue

See **[lab-index.md](lab-index.md)** for the full catalogue of 30 labs, grouped into eight projects, including their objectives and progress status.

## Standard workflow

1. **Define the requirement:** describe the business or technical problem.
2. **Design:** draw the topology and prepare the IP-addressing plan.
3. **Build:** create the topology in eNSP and configure the devices.
4. **Validate:** run the planned tests and save the actual outputs or screenshots.
5. **Troubleshoot:** introduce or investigate faults and document the diagnosis.
6. **Conclude:** record what worked, limitations, and lessons learned.

## Evidence and completion criteria

A lab is considered **Completed** only when:

- The topology and configuration are saved.
- The required tests have actually been executed.
- Results are recorded in the lab documentation.
- Relevant screenshots or command outputs are included.
- Known limitations are stated honestly.

Use these status values in `lab-index.md`:

- `Not started`
- `In progress`
- `Testing`
- `Completed`

Do not mark a lab as completed based only on writing a configuration. Distinguish between **configured**, **tested**, and **verified**.

## Suggested evidence

Depending on the lab, include:

- eNSP topology screenshot and the native project file, if practical.
- Device configuration exports (`.cfg` or `.txt`, depending on the tool).
- Relevant command outputs, such as interface status, VLAN tables, routing tables, neighbor state, and logs.
- Ping and traceroute results.
- A short troubleshooting report and a validation matrix.

Never publish confidential configurations, IP addresses, diagrams, credentials, or other information from a former employer. Use fictional names, addressing, and scenarios.

## Technology scope

**Primary platform:** Huawei eNSP and Huawei VRP CLI.

**Supporting tools:** diagrams.net (draw.io) for diagrams, Wireshark where packet capture is available, Git/GitHub for version control, and Markdown for documentation.

Some Windows Server, Linux, storage, backup, and monitoring scenarios require separate virtual machines or software outside eNSP. Document those components as external dependencies rather than implying that eNSP emulates them.

## Important limitations

This is a simulation and learning portfolio, not evidence of production deployment. eNSP does not reproduce every hardware feature or operational behavior of physical equipment. State the exact device models, software versions, and features used in each lab whenever known.

## About

This repository is maintained as a personal technical-learning and career portfolio. All scenarios are fictional and created for educational purposes.
