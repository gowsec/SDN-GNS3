# Building an SDN Overlay with OVN


![Project Status](https://img.shields.io/badge/status-in%20progress-orange) ![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04%20LTS-E95420?logo=ubuntu&logoColor=white) ![OVN](https://img.shields.io/badge/SDN-OVN-1F6FEB) ![Open vSwitch](https://img.shields.io/badge/Virtual%20Switch-Open%20vSwitch-4B7BEC) ![Overlay](https://img.shields.io/badge/Overlay-Geneve-7B61A8) ![Automation](https://img.shields.io/badge/Scripting-Bash-4EAA25?logo=gnubash&logoColor=white)


A hands-on lab for building a **multi-host Software-Defined Networking (SDN) overlay** with **Open Virtual Network (OVN)** and **Open vSwitch (OVS)**. The project demonstrates how logical networks and network services can be defined centrally and implemented across multiple Linux hosts.

> **Project status:** Work in progress. This repository is intended to contain the deployment configuration, reusable scripts, verification steps, packet-capture evidence, and final technical report as the lab is completed. The status badge will be updated when the implementation is verified.

---

## Objectives

By completing this project, the lab aims to demonstrate how to:

- Understand the OVN architecture: Northbound Database, `ovn-northd`, Southbound Database, and `ovn-controller`.
- Connect workloads on different hosts through a Geneve overlay.
- Inspect Geneve encapsulation, the VNI, and OVN metadata in packet captures.
- Build logical switches and a distributed logical router.
- Configure a gateway, SNAT, and DNAT (floating IP).
- Apply stateful ACLs as a distributed firewall.
- Use OVN's native DHCP and Layer 4 load-balancing features.
- Troubleshoot logical and physical forwarding with OVN and OVS command-line tools.

## Architecture

The lab uses **three Ubuntu Server virtual machines** connected through a host-only underlay network. Each machine also has a NAT interface for Internet access and package installation.

| Node | Underlay IP | OVN role | Workloads |
|---|---:|---|---|
| `central` | `192.168.56.10` | Northbound/Southbound databases, `ovn-northd`, `ovn-controller`, gateway chassis | `br-ex` simulated external network |
| `host1` | `192.168.56.11` | OVN chassis running `ovn-controller` | `vm1`, `vm3` |
| `host2` | `192.168.56.12` | OVN chassis running `ovn-controller` | `vm2`, `vm4` |

### Physical / deployment topology

```mermaid
flowchart TB
    subgraph LAB[Virtualization host - underlay 192.168.56.0/24]
      subgraph CENTRAL[central - 192.168.56.10]
        CP[OVN NB/SB DB + ovn-northd]
        GW[ovn-controller<br/>Gateway chassis]
        EXT[br-ex 172.16.0.1<br/>Simulated external network]
        GW --- EXT
      end
      H1[host1 - 192.168.56.11<br/>ovn-controller]
      H2[host2 - 192.168.56.12<br/>ovn-controller]
    end
    GW <-->|Geneve UDP 6081| H1
    GW <-->|Geneve UDP 6081| H2
    H1 <-->|Geneve UDP 6081| H2
```

All three chassis are connected by a full mesh of Geneve tunnels. Each `ovn-controller` also connects to the Southbound database on `central` (TCP `6642`).

### Logical network topology

The logical network is built across the OVN chassis. `vm1` and `vm2` share `ls1`; `vm3` and `vm4` connect to `ls2`. Logical router `lr1` connects the tenant networks and the public logical switch. Its public gateway port is hosted on `central`.

```mermaid
flowchart TB
    subgraph HOST1[host1]
      VM1[vm1<br/>10.0.1.10]
      VM3[vm3<br/>10.0.2.10]
    end
    subgraph HOST2[host2]
      VM2[vm2<br/>10.0.1.20]
      VM4[vm4<br/>10.0.2.20<br/>DHCP]
    end
    LS1[Logical switch ls1<br/>10.0.1.0/24]
    LS2[Logical switch ls2<br/>10.0.2.0/24]
    LR[Logical router lr1<br/>10.0.1.1 / 10.0.2.1 / 172.16.0.100<br/>SNAT 172.16.0.100<br/>Floating IP 172.16.0.110 to vm1]
    PUB[Public logical switch<br/>172.16.0.0/24]
    GW[central: br-ex<br/>172.16.0.1]
    VIP[Load balancer VIP<br/>10.0.100.100:80]

    VM1 --- LS1
    VM2 --- LS1
    VM3 --- LS2
    VM4 --- LS2
    LS1 --- LR
    LS2 --- LR
    LR --- PUB
    PUB --- GW
    LS2 -. client access .-> VIP
    VIP -.-> VM1
    VIP -.-> VM2
```

### Workload clarification

`vm1`–`vm4` are **Linux network namespaces attached to OVS**, not four additional Ubuntu virtual machines. They behave like separate network endpoints for the lab while using much less memory than full VMs. The three Ubuntu VMs are the actual hosts/chassis in this topology.

## Network Addressing

| Component | Network / Address | Purpose |
|---|---|---|
| Underlay | `192.168.56.0/24` | Host-to-host connectivity and Geneve transport |
| `ls1` | `10.0.1.0/24` | First tenant logical network |
| `ls2` | `10.0.2.0/24` | Second tenant logical network |
| `lr1` port on `ls1` | `10.0.1.1` | Default gateway for `ls1` |
| `lr1` port on `ls2` | `10.0.2.1` | Default gateway for `ls2` |
| `vm1` | `10.0.1.10` | Workload on `host1` |
| `vm2` | `10.0.1.20` | Workload on `host2` |
| `vm3` | `10.0.2.10` | Web-server / ACL target on `host1` |
| `vm4` | `10.0.2.20` (DHCP) | DHCP client and load-balancer client on `host2` |
| Public gateway port | `172.16.0.100` | OVN router external-facing address and SNAT address |
| Simulated external network | `172.16.0.1` | `br-ex` address on `central` |
| Floating IP | `172.16.0.110` | DNAT/SNAT mapping to `vm1` |
| Load-balancer VIP | `10.0.100.100:80` | L4 TCP service exposed to clients on `ls2` |

## Lab Scope

The implementation follows five parts from the lab specification.

### Part 1 — Install and Connect OVN

- Install OVN and Open vSwitch packages on the three Ubuntu nodes.
- Expose the OVN Northbound and Southbound databases on the lab underlay.
- Configure each chassis with its SB database endpoint, Geneve encapsulation type, underlay IP, and system ID.
- Verify that all three chassis register in the Southbound database and that integration bridges / Geneve tunnel ports are created.

### Part 2 — Logical Switch and Geneve Overlay

- Create the `ls1` logical switch and logical ports for `vm1` and `vm2`.
- Create the workload network namespaces and attach them to `br-int` using OVS interfaces and OVN `iface-id` bindings.
- Verify cross-host connectivity.
- Capture Geneve traffic and identify the outer IP addresses, UDP port `6081`, VNI, OVN Geneve option (class `0x0102`), and inner Ethernet frame.
- Match the VNI and logical port keys with the corresponding OVN Southbound database `tunnel_key` values.

### Part 3 — Logical Router, Gateway, and NAT

- Create `ls2`, attach `vm3`, and build logical router `lr1` between `ls1` and `ls2`.
- Verify distributed routing between the logical networks.
- Create `br-ex` and map `physnet1` to it on `central`.
- Connect the router to the public logical switch and pin its public gateway port to `central`.
- Configure a default route, SNAT for tenant traffic, and a floating-IP DNAT/SNAT mapping for `vm1`.

### Part 4 — ACLs as a Distributed Firewall

- Run HTTP and TCP test services on `vm3`.
- Create a port group for `vm3` and apply a default-deny IPv4 policy.
- Allow TCP destination port `80` from any source and allow ICMP from `vm1`.
- Verify allowed and denied traffic, stateful return traffic, ACL logging, and connection-tracking entries.
- Add a source-side (`from-lport`) ACL that blocks `vm2` from reaching `vm3` on TCP port `2222`.

### Part 5 — Native DHCP and Layer 4 Load Balancer

- Configure OVN DHCP options for `ls2` and assign them to `vm4`'s logical port.
- Verify that `vm4` receives `10.0.2.20/24` and the expected default route.
- Run HTTP backends on `vm1` and `vm2`.
- Configure an L4 TCP load balancer with VIP `10.0.100.100:80` and both backends.
- Send repeated requests from `vm4` and verify that responses come from both backends.
- Inspect connection-tracking entries. Backend health-check configuration is an optional extension in the lab specification.

## Requirements

The lab specification calls for:

- Three Ubuntu Server VMs (Ubuntu 24.04 LTS; Ubuntu 22.04 is also supported by the lab instructions).
- Each VM: 2 vCPU, 2 GB RAM, and two network interfaces.
  - NIC 1: NAT for Internet access and package installation.
  - NIC 2: host-only underlay on `192.168.56.0/24`.
- Packages:
  - `central`: `ovn-central`, `ovn-host`, `openvswitch-switch`, `tcpdump`
  - `host1`, `host2`: `ovn-host`, `openvswitch-switch`, `tcpdump`, `curl`, `netcat-openbsd`, `isc-dhcp-client`
  - `python3` on the hosts for the HTTP test servers
- Basic familiarity with Linux networking, network namespaces, SDN/OpenFlow, overlay networking, Geneve, and `tcpdump`.
- Wireshark is recommended for packet inspection.

> The underlay interface name may differ by environment. The lab handout uses `enp0s8` as an example; check the actual interface with `ip -br a` before running commands.

## Deployment Workflow

The intended deployment sequence is:

1. Prepare the three Ubuntu VMs and configure their NAT and host-only interfaces.
2. Install and configure OVN Central on `central`.
3. Install and register the OVN chassis on `host1` and `host2`.
4. Verify chassis registration and Geneve tunnel creation.
5. Create the workload namespaces and logical switches.
6. Implement routing, gateway connectivity, and NAT.
7. Configure and test ACL policies.
8. Configure DHCP and the L4 load balancer.
9. Capture evidence, run the verification checks, and write the technical report.

Detailed, repeatable commands and scripts will be documented in the repository as the implementation is completed. Always confirm the node label (`central`, `host1`, or `host2`) before running a command.

## Verification and Troubleshooting Tools

The following commands are central to inspecting the OVN/OVS control and data paths:

| Tool | What it is used for |
|---|---|
| `ovn-nbctl` | Inspect and configure the Northbound logical network intent |
| `ovn-sbctl` | Inspect chassis, bindings, tunnel keys, and Southbound state |
| `ovn-trace` | Trace a hypothetical packet through the OVN logical pipeline |
| `ovs-vsctl` | Inspect and configure Open vSwitch bridges, ports, and external IDs |
| `ovs-ofctl` | Inspect OpenFlow rules installed on a bridge such as `br-int` |
| `ovs-appctl` | Inspect OVS datapath and connection-tracking state |
| `tcpdump` | Capture packets on underlay or bridge interfaces |
| Wireshark | Decode and inspect Geneve packet headers and metadata |

Useful initial checks include:

```bash
# On central: check chassis and their encapsulation information
sudo ovn-sbctl show

# On a host: inspect OVS bridges and tunnel ports
sudo ovs-vsctl show

# On a host: inspect OpenFlow rules installed on br-int
sudo ovs-ofctl dump-flows br-int

# On a host: capture Geneve traffic on the underlay interface
sudo tcpdump -i enp0s8 -nn -vv udp port 6081
```

Replace `enp0s8` with the actual underlay interface name in your environment.

## Evidence and Deliverables

The assignment is submitted as **one PDF report** plus the `geneve.pcap` file. The report covers:

- The five checkpoints.
- The 12 in-lab questions.
- The 5 review questions at the end of the handout.
- One `ovn-trace --detailed` output, annotated stage by stage.

| Graded item | Expected evidence | Points |
|---|---|---:|
| Checkpoint 1: chassis and tunnels | Three chassis in `ovn-sbctl show` | 10 |
| Checkpoint 2: Geneve overlay | Wireshark screenshot; VNI and port keys matched to `tunnel_key` | 20 |
| Checkpoint 3: routing and NAT | Distributed-routing explanation, SNAT and DNAT verification | 20 |
| Checkpoint 4: distributed firewall | Five ACL test results, `web-deny` log line, `from-lport` rule | 20 |
| Checkpoint 5: DHCP and load balancing | DHCP lease, backend distribution, VIP conntrack entries | 15 |
| `ovn-trace --detailed` | Annotated output | 15 |
| **Total** | | **100** |

## Repository Structure

Planned layout (folders are added as the work is completed):

```text
ovn-sdn-overlay-lab/
├── README.md
├── .gitignore
├── scripts/      # Setup scripts per part, add-vm.sh, cleanup.sh
├── tests/        # Verification of both allowed and blocked traffic
├── docs/         # Architecture and troubleshooting notes
└── evidence/     # part-1 ... part-5, ovn-trace
```

Check packet captures and logs for sensitive information before committing them.

## Safety and Lab Boundaries

- This repository describes an isolated educational lab, not a production-ready cloud network deployment.
- The lab handout opens the OVN databases with `ptcp:6641:0.0.0.0` and `ptcp:6642:0.0.0.0`, which listens on **every** interface (including NAT) without authentication or encryption. To limit them to the underlay, use `ptcp:6641:192.168.56.10` and `ptcp:6642:192.168.56.10`. Use this setup only in an isolated lab.
- Do not commit passwords, SSH private keys, API tokens, or real `.env` files.
- Review packet captures and logs before publishing them.
- Confirm interface names and IP addresses before applying network commands; incorrect settings can interrupt connectivity to a VM.

## References

- [OVN — Open Virtual Network documentation](https://www.ovn.org/)
- [Open vSwitch documentation](https://docs.openvswitch.org/)
- [OVN Northbound database schema and command reference](https://www.ovn.org/support/dist-docs/ovn-nb.5.html)
- [OVN Southbound database schema and command reference](https://www.ovn.org/support/dist-docs/ovn-sb.5.html)

---

**Note:** This project follows the supplied *Building an SDN Overlay with OVN* lab specification. Commands, scripts, test results, and evidence should be added only after they have been run and verified in the actual lab environment.