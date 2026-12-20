# Network Verification and Test Results

## 1. Project Overview

This document records the verification tests performed on the EIGRP and eBGP multi-AS network.

The objective was to confirm that both autonomous systems exchange routing information and that end devices can communicate across the network.

## 2. EIGRP Neighbor Verification

Command:

```cisco
show ip eigrp neighbors
```

**Result:** EIGRP neighbor relationships were successfully established within AS 100 and AS 200.

## 3. BGP Neighbor Verification

Command:

```cisco
show ip bgp summary
```

### R2 — AS 100

- Neighbor: 10.0.1.14
- Remote AS: 200
- Received prefixes: 4
- Session status: Established

### R3 — AS 200

- Neighbor: 10.0.1.13
- Remote AS: 100
- Received prefixes: 4
- Session status: Established

## 4. BGP Routing Table Verification

Command:

```cisco
show ip bgp
```

**Result:** BGP routing tables showed routes exchanged between AS 100 and AS 200.

The exchanged prefixes included:

- 192.168.10.0/24
- 192.168.40.0/24
- 10.0.1.0/30
- 10.0.1.4/30
- 10.0.1.8/30
- 10.0.1.16/30
- 10.0.1.20/30
- 10.0.1.24/30

## 5. Routing Table Verification

Commands:

```cisco
show ip route
show ip route eigrp
show ip route bgp
```

**Result:** Routing information was exchanged between the routing domains after mutual redistribution was configured.

## 6. End-to-End Connectivity Test

**Test objective:** Verify communication between PCs located in different autonomous systems.

Test method:

```cisco
ping <remote-PC-IP-address>
```

**Result:** Successful ping communication was confirmed between PCs in different autonomous systems after route redistribution was configured.

## 7. Troubleshooting

### Initial problem

PCs in different autonomous systems could not communicate.

An unreachable destination message was returned by the local gateway.

### Solution

Mutual route redistribution was configured on R2 and R3:

- EIGRP-to-BGP redistribution.
- BGP-to-EIGRP redistribution with the required EIGRP seed metric.

### Final outcome

End-to-end communication between the two autonomous systems was successfully established.

## 8. Conclusion

The verification process confirmed that:

- EIGRP neighbors were established.
- The eBGP session was established.
- Routing information was exchanged between autonomous systems.
- Mutual route redistribution worked.
- End-to-end PC connectivity was successful.

**Project Status:** Successfully configured and tested in Cisco Packet Tracer.

**Evidence note:** Screenshots of actual command outputs and successful ping tests should be added to this repository as supporting evidence.
