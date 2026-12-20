# CCNP-EIGRP-CONFIGURATION
EIGRP COFIGURATION PROTOCOL IMPLEMENTATION
# CCNP EIGRP and eBGP Multi-AS Network Configuration

## Project Overview

This project demonstrates the configuration and implementation of a multi-autonomous-system network using **EIGRP (Enhanced Interior Gateway Routing Protocol)** and **eBGP (External Border Gateway Protocol)** in Cisco Packet Tracer.

The network consists of two autonomous systems connected through an eBGP peering relationship. Each autonomous system uses EIGRP as its internal routing protocol, while eBGP enables communication and route exchange between the two autonomous systems.

The project also demonstrates mutual route redistribution between EIGRP and BGP to achieve end-to-end connectivity across the entire network.

## Project Objectives

- Configure EIGRP in two separate autonomous systems.
- Establish EIGRP neighbor relationships.
- Configure eBGP peering between two border routers.
- Exchange routing information between autonomous systems.
- Implement mutual redistribution between EIGRP and BGP.
- Verify end-to-end connectivity between different networks.
- Troubleshoot routing and connectivity problems.

## Network Architecture
![EIGRP and eBGP Multi-AS Network Topology](topology/network-topology.png)
The lab consists of two autonomous systems:

| Autonomous System | Routing Protocol | Routers |
|---|---|---|
| AS 100 | EIGRP 100 | R0, R1, R2 |
| AS 200 | EIGRP 200 | R3, R4, R5 |

**Border Routers:**
- R2 connects AS 100 to AS 200.
- R3 connects AS 200 to AS 100.
- R2 and R3 establish an eBGP peering relationship.

## Technologies and Tools

- Cisco Packet Tracer
- Cisco IOS CLI
- EIGRP
- eBGP
- IPv4 Addressing
- Route Redistribution
- Network Troubleshooting

## Key Configurations

### 1. EIGRP Configuration — AS 100

```cisco
router eigrp 100
 network <AS100_NETWORK>
 no auto-summary
```

### 2. EIGRP Configuration — AS 200

```cisco
router eigrp 200
 network <AS200_NETWORK>
 no auto-summary
```

### 3. eBGP Configuration — R2

```cisco
router bgp 100
 neighbor 10.0.1.14 remote-as 200
 redistribute eigrp 100
```

### 4. eBGP Configuration — R3

```cisco
router bgp 200
 neighbor 10.0.1.13 remote-as 100
 redistribute eigrp 200
```

### 5. BGP-to-EIGRP Redistribution

**On R2:**

```cisco
router eigrp 100
 redistribute bgp 100 metric 10000 100 255 1 1500
```

**On R3:**

```cisco
router eigrp 200
 redistribute bgp 200 metric 10000 100 255 1 1500
```

*Note: Replace the EIGRP network placeholders with the exact network statements used on each router. These examples show the key routing configuration, not every interface or network command in the lab.*

## Verification Commands

The following commands were used to verify routing and connectivity:

```cisco
show ip interface brief
show ip eigrp neighbors
show ip route
show ip route eigrp
show ip bgp summary
show ip bgp
show ip protocols
ping <destination-ip>
traceroute <destination-ip>
```

## Project Results

The configuration was successfully completed.

- EIGRP neighbor relationships were established within both autonomous systems.
- The eBGP session between R2 and R3 reached the established state.
- Routing information was exchanged between AS 100 and AS 200.
- Mutual route redistribution was configured.
- End-to-end communication between PCs in different autonomous systems was successfully tested using ping.

## Real-World Applications

This network design demonstrates concepts used in:

- Enterprise networks with multiple routing domains.
- Organizations connecting separate autonomous systems.
- Service provider and enterprise network interconnections.
- Large-scale networks requiring dynamic routing.
- Advanced routing and network engineering environments.

## Repository Structure

```text
CCNP-EIGRP-CONFIGURATION/
│
├── README.md
├── topology/
├── configurations/
├── documentation/
├── verification/
└── presentation/
```

## Skills Demonstrated

- Cisco router configuration
- Dynamic routing protocols
- EIGRP implementation
- External BGP configuration
- Route redistribution
- Routing table analysis
- Network troubleshooting
- End-to-end connectivity verification

## Conclusion

This project provided practical experience in configuring and troubleshooting a multi-AS network using EIGRP and eBGP.

It demonstrates the ability to implement dynamic routing, exchange routes between autonomous systems, and establish end-to-end network connectivity.

**Project Category:** CCNP Routing and Switching Lab  
**Platform:** Cisco Packet Tracer  
**Author:** Keita Nvamba
