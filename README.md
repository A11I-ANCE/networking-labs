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
  ## Lab 2: Connecting two networks with a router

### Objective
Connect two separate IPv4 networks through a router, configure default gateways, and confirm that devices on different networks can communicate.

### Devices used
- 2 PCs (PC0, PC1)
- 2 Cisco 2960 switches (Switch0, Switch1)
- 1 Cisco 2911 router (Router0)
- Copper straight-through cables

### Network configuration

| Device | Interface | IPv4 address | Subnet mask | Default gateway |
|--------|-----------|--------------|-------------|-----------------|
| PC0 | FastEthernet0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC1 | FastEthernet0 | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |
| Router0 | GigabitEthernet0/0 | 192.168.1.1 | 255.255.255.0 | n/a |
| Router0 | GigabitEthernet0/1 | 192.168.2.1 | 255.255.255.0 | n/a |

### Topology
![Topology](lab2-topology.png)

### Router configuration
```
enable
configure terminal
interface gigabitEthernet0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
exit
interface gigabitEthernet0/1
ip address 192.168.2.1 255.255.255.0
no shutdown
end
write memory
```

### Verification
`show ip interface brief` confirms both router interfaces are up with the correct addresses:

![Router interfaces](lab2-router.png)

Ping from PC0 to its gateway (192.168.1.1) and to PC1 (192.168.2.10) across the router:

![Ping result](lab2-ping.png)

### Result
PC0 reached its gateway with 0% loss, and reached PC1 on the other network with 3 of 4 replies. The first request timed out while ARP resolved the addresses, which is expected when crossing a router for the first time.

### What I learned
- A router connects different networks, and each of its interfaces needs an IP address in its own network.
- Router interfaces are shut down by default, so `no shutdown` is needed to enable them.
- A default gateway tells a PC where to send traffic meant for another network.
- TTL drops by 1 at each router hop (128 became 127 here), which shows the packet passed through the router.
- The first ping can time out because of ARP.

### Files
- `lab2-router-two-networks.pkt`: the Packet Tracer file
