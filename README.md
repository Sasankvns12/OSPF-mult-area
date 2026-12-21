# OSPF Multi-Area Project

## Repository description
A GNS3 routing lab demonstrating multi-area OSPF (Area 0, a Stub Area, and an NSSA), OSPF Area Border Routers (ABRs).
## Project overview
This project is based on the attached GNS3 topology.

### Routing design

- **OSPF process:** 1
- **Area 0 (backbone):** R1, R2, R3 and the R1–R2 / R1–R3 transit networks
- **Area 1 (Stub):** R2, R4 and R5
- **Area 2 (NSSA):** R3, R6 and R7
- **LAN:** PC1 is connected to R5 on `192.168.2.0/24`

> Addressing note: the topology image shows abbreviated addresses (for example, `21.1` and `21.2`). This repository expands them to `192.168.21.1` and `192.168.21.2`. The sample configuration assumes `/24` masks on all shown links. Change masks or interface names if your GNS3 nodes use different values.

## Addressing table

Router IDs from the diagram: R1 `1.1.1.1`, R2 `2.2.2.2`, R3 `3.3.3.3`, R4 `4.4.4.4`, R5 `5.5.5.5`, R6 `6.6.6.6`, R7 `7.7.7.7`.

## Files

- `README.md` — project explanation, topology, addressing, and verification.
- `configs/ospf_configurations.txt` — example Cisco IOS-style configurations and verification commands.

## Suggested setup order

1. Add IP addresses and bring all interfaces up (`no shutdown`).
2. Configure OSPF on R1–R7, including the Stub and NSSA area settings.
3. Confirm OSPF neighbors and BGP neighbors are established.
4. Test routing and end-to-end reachability.

## Verification commands

```text
show ip interface brief
show ip ospf neighbor
show ip ospf
show ip route ospf
show ip route
show ip protocols
ping <destination-ip>
traceroute <destination-ip>
```

## Important notes

- This is a learning template, not a guaranteed drop-in configuration. GNS3 router images may use different interface names or support different command syntax.
- Configure the `area 1 stub` option consistently on every router participating in Area 1.
- Configure the `area 2 nssa` option consistently on every router participating in Area 2.
- The example uses redistribution between OSPF at R1 and R7 so that internal OSPF routes can be exchanged. 
- The PC1 VPCS address is not visible in the diagram. Example: set PC1 to `192.168.2.1/24` with gateway `192.168.2.100`.
