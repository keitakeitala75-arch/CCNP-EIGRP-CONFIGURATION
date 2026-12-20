# Technical Project Report
## EIGRP and eBGP Multi-Autonomous System Network

### 1. Introduction

This project implements a multi-autonomous-system network using Cisco Packet Tracer.

The objective is to configure two independent routing domains, exchange routing information between them, and establish end-to-end connectivity between their networks.

### 2. Network Design

The network contains two autonomous systems.
![EIGRP and eBGP Multi-AS Network Topology](/network-topology.png)

*Figure 1: Complete network topology showing AS 100, AS 200, and the eBGP connection between R2 and R3.*
| Autonomous System | Internal Routing Protocol | Routers |
|---|---|---|
| AS 100 | EIGRP 100 | R0, R1, R2 |
| AS 200 | EIGRP 200 | R3, R4, R5 |

R2 and R3 are the border routers. They establish an external BGP connection.

### 3. IP Addressing

The R2–R3 transit network uses:

| Device | Interface | IP address |
|---|---|---|
| R2 | Serial0/3/0 | 10.0.1.13/30 |
| R3 | Serial0/3/0 | 10.0.1.14/30 |

The internal LAN prefixes include:

- AS 100: 192.168.10.0/24
- AS 200: 192.168.40.0/24

The internal serial links use /30 subnets.

### 4. Routing Protocol Implementation

#### EIGRP

EIGRP provides dynamic routing within each autonomous system.

- AS 100 uses EIGRP autonomous system number 100.
- AS 200 uses EIGRP autonomous system number 200.

EIGRP neighbor relationships were established between the internal routers.

#### eBGP

External BGP connects the two autonomous systems.

R2 uses BGP AS 100 and peers with R3 at 10.0.1.14.

R3 uses BGP AS 200 and peers with R2 at 10.0.1.13.

The BGP peering session was successfully established.

### 5. Route Redistribution

Redistribution allows routes learned through one routing protocol to be introduced into another.

The project uses mutual redistribution on both border routers.

**EIGRP into BGP:**
- R2 redistributes EIGRP 100 into BGP 100.
- R3 redistributes EIGRP 200 into BGP 200.

**BGP into EIGRP:**
- R2 redistributes BGP 100 into EIGRP 100.
- R3 redistributes BGP 200 into EIGRP 200.

An EIGRP seed metric is specified for BGP-to-EIGRP redistribution.

### 6. Verification and Troubleshooting

The following commands were used to examine routing and neighbor relationships:

```cisco
show ip eigrp neighbors
show ip bgp summary
show ip bgp
show ip route
show ip protocols
show ip interface brief
```

Connectivity was tested using ping between PCs located in different autonomous systems.

Initially, remote networks were unreachable. After configuring mutual redistribution, end-to-end communication succeeded.

### 7. Challenges and Solutions

| Challenge | Solution |
|---|---|
| Remote AS networks unreachable | Configure mutual route redistribution |
| EIGRP requires a metric for BGP routes | Specify an EIGRP seed metric |
| Verify external routing relationship | Use `show ip bgp summary` |
| Verify internal routing relationships | Use `show ip eigrp neighbors` |

### 8. Security and Production Considerations

This is a learning lab. A production deployment should include:

- Route maps and prefix lists to control redistributed routes.
- Route tagging to help prevent redistribution feedback loops.
- Filtering of unwanted prefixes.
- Appropriate routing authentication where supported.
- Monitoring and configuration backups.
- A documented IP addressing and routing policy.

### 9. Project Outcome

The lab achieved its main objectives:

- Two EIGRP autonomous systems were configured.
- An eBGP session was established between R2 and R3.
- Routing information was exchanged between both autonomous systems.
- Mutual route redistribution was implemented.
- PCs in different autonomous systems successfully communicated.

### 10. Conclusion

This project provided practical experience with enterprise routing concepts, including EIGRP, eBGP, route redistribution, routing table analysis, and network troubleshooting.

It demonstrates practical knowledge relevant to advanced Cisco routing and network engineering studies.

**Platform:** Cisco Packet Tracer  
**Project:** CCNP EIGRP Configuration  
**Author:** Keita Nvamba
