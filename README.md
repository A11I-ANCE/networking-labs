# networking-labs
# Networking Labs

Hands-on networking labs built in Cisco Packet Tracer as part of my studies in network engineering and cloud computing at Covenant University.

## Lab 1: Two PCs connected through a switch

### Objective
Build a small local network, assign static IPv4 addresses, and confirm connectivity with ping.

### Devices used
- 2 PCs (PC0, PC1)
- 1 Cisco 2960 switch
- 2 copper straight-through cables

### Network configuration

| Device | Interface | IPv4 address | Subnet mask |
|--------|-----------|--------------|-------------|
| PC0 | FastEthernet0 | 192.168.1.10 | 255.255.255.0 |
| PC1 | FastEthernet0 | 192.168.1.11 | 255.255.255.0 |

Switch ports used: FastEthernet0/1 (PC0) and FastEthernet0/2 (PC1).

### Topology
![Topology](topology.png)

### Steps
1. Placed 2 PCs and a 2960 switch in the workspace.
2. Connected each PC to the switch with copper straight-through cables.
3. Assigned static IPv4 addresses to both PCs, using the same subnet.
4. Ran `ping 192.168.1.11` from PC0 to test connectivity.

### Result
All 4 ping packets were sent and received with 0% loss, which confirms the two PCs can communicate through the switch.

![Ping result](ping.png)

### What I learned
- A switch connects devices on the same local network.
- Each device needs a unique IP address, and devices on the same network share the same subnet mask.
- Ping tests whether one device can reach another.

### Files
- `lab1-two-pcs-switch.pkt`: the Packet Tracer file
