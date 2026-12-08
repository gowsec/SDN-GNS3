# SDN Overlay with OVN and Open vSwitch

![Status](https://img.shields.io/badge/status-in%20progress-orange) ![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420?logo=ubuntu&logoColor=white) ![OVN](https://img.shields.io/badge/SDN-OVN-1F6FEB) ![Geneve](https://img.shields.io/badge/Overlay-Geneve-7B61A8)

A three-node software-defined network lab. Logical switches, routing, firewall rules, DHCP and load balancing are declared centrally in OVN and enforced by Open vSwitch on each Linux host, without dedicated network appliances.

## Architecture

```mermaid
flowchart TB
    subgraph C[central 192.168.56.10]
        DB[NB DB, ovn-northd, SB DB]
        GW[Gateway chassis<br/>NAT to br-ex]
    end
    subgraph H1[host1 192.168.56.11]
        A[vm1 10.0.1.10<br/>vm3 10.0.2.10]
    end
    subgraph H2[host2 192.168.56.12]
        B[vm2 10.0.1.20<br/>vm4 10.0.2.20]
    end
    GW <-->|Geneve| A
    GW <-->|Geneve| B
    A <-->|Geneve| B
```

Workloads are Linux network namespaces attached to OVS. `vm1` and `vm2` share subnet `10.0.1.0/24`, `vm3` and `vm4` share `10.0.2.0/24`, and a distributed logical router connects the two.

## Scope and Progress

- [ ] **Overlay:** three chassis connected by Geneve tunnels
- [ ] **Routing and NAT:** distributed router, SNAT and floating IP
- [ ] **Security:** stateful ACLs as a distributed firewall
- [ ] **Services:** native DHCP and Layer 4 load balancer
- [ ] **Analysis:** packet capture and `ovn-trace` walkthrough

## Skills Practiced

- Software-defined networking: control plane and data plane separation
- Linux networking: network namespaces, Open vSwitch, OpenFlow
- Network security: stateful filtering and connection tracking
- Troubleshooting: `ovn-trace`, `ovs-ofctl`, `tcpdump`, Wireshark

## Environment

Three Ubuntu Server 24.04 VMs (2 vCPU, 2 GB RAM each), each with a NAT interface and a host-only interface on `192.168.56.0/24`.

This is an isolated educational lab, not a production deployment.