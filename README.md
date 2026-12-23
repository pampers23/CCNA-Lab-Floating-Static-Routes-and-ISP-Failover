# CCNA Lab: Floating Static Routes and ISP Failover

## Description

This project demonstrates how to configure floating static routes in Cisco Packet Tracer to provide a backup path when the primary ISP connection becomes unavailable.

The network uses two ISP routers:
- **ISP1:** Primary internet connection with an administrative distance (AD) of 1.
- **ISP2:** Backup internet connection with an administrative distance (AD) of 10.

The lab demonstrates how a router selects the preferred route, switches to a backup route when the primary route becomes unavailable, and restores the primary route when connectivity returns.

## Learning Objectives

- Understand static default routes.
- Understand administrative distance (AD).
- Configure floating static routes.
- Understand primary and backup routing paths.
- Verify routing decisions using `show ip route`.
- Simulate ISP failure and route failover.
- Verify automatic restoration of the primary route.

## Network Topology

**PC → Switch → R1 → ISP1**

**R1 → ISP2 (Backup Connection)**

The backup connection uses an HWIC-4ESW module on R1. Since its ports are Layer 2 switchports, VLAN 10 is configured with an SVI to provide the Layer 3 IP address.

## IP Addressing

| Device | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| PC | FastEthernet0 | 192.168.10.10 | 255.255.255.0 |
| R1 | G0/0 | 192.168.10.1 | 255.255.255.0 |
| R1 | G0/1 | 203.0.113.1 | 255.255.255.252 |
| ISP1 | G0/0 | 203.0.113.2 | 255.255.255.252 |
| ISP1 | G0/1 | 198.51.100.1 | 255.255.255.0 |
| Server | FastEthernet0 | 198.51.100.10 | 255.255.255.0 |
| R1 | VLAN 10 | 10.0.0.1 | 255.255.255.252 |
| ISP2 | G0/0 | 10.0.0.2 | 255.255.255.252 |

## Step-by-Step Implementation

### Step 1: Configure the Primary ISP Connection

Configure R1's connection to ISP1.

R1:
```cisco
interface GigabitEthernet0/1
ip address 203.0.113.1 255.255.255.252
no shutdown
```

ISP1:
```cisco
interface GigabitEthernet0/0
ip address 203.0.113.2 255.255.255.252
no shutdown
```

### Step 2: Configure the Primary Default Route

On R1:
```cisco
ip route 0.0.0.0 0.0.0.0 203.0.113.2
```

This sends traffic for destinations without a more specific route through ISP1.

### Step 3: Configure the Backup ISP Connection

Install the HWIC-4ESW module on R1.

Configure the switchport and VLAN 10 SVI:

```cisco
configure terminal
interface FastEthernet0/3/0
switchport mode access
switchport access vlan 10
no shutdown
exit
vlan 10
exit
interface vlan 10
ip address 10.0.0.1 255.255.255.252
no shutdown
```

Configure ISP2:

```cisco
interface GigabitEthernet0/0
ip address 10.0.0.2 255.255.255.252
no shutdown
```

Connect R1's FastEthernet0/3/0 to ISP2's GigabitEthernet0/0.

### Step 4: Verify Connectivity to ISP2

On R1:

```cisco
ping 10.0.0.2
```

Expected result: 5 successful replies.

### Step 5: Configure ISP2's Return Route

On ISP2:

```cisco
ip route 192.168.10.0 255.255.255.0 10.0.0.1
```

This allows ISP2 to route traffic back to the internal LAN.

### Step 6: Configure the Floating Static Route

On R1:

```cisco
ip route 0.0.0.0 0.0.0.0 10.0.0.2 10
```

The final `10` represents the administrative distance.

- ISP1: AD 1 (primary).
- ISP2: AD 10 (backup).

The router prefers the route with the lower administrative distance.

### Step 7: Verify Both Routes

On R1:

```cisco
show ip route
```

Expected primary route:

```text
S* 0.0.0.0/0 [1/0] via 203.0.113.2
```

The backup route is configured but is not installed in the routing table while the primary route is preferred.

### Step 8: Simulate Primary ISP Failure

On R1:

```cisco
configure terminal
interface GigabitEthernet0/1
shutdown
end
```

Check the routing table:

```cisco
show ip route
```

Expected backup route:

```text
S* 0.0.0.0/0 [10/0] via 10.0.0.2
```

The router now selects ISP2 because the primary route is no longer available.

### Step 9: Restore the Primary ISP Connection

On R1:

```cisco
configure terminal
interface GigabitEthernet0/1
no shutdown
end
```

Check the routing table again:

```cisco
show ip route
```

Expected primary route:

```text
S* 0.0.0.0/0 [1/0] via 203.0.113.2
```

The primary route is preferred again because its administrative distance is lower.

## Results

The lab successfully demonstrated:

- Successful communication between R1 and ISP2.
- Primary default route selection through ISP1.
- Automatic selection of the backup floating static route after simulating primary link failure.
- Restoration of the primary route after the link returned.

## Important Note

This lab simulates failure by shutting down the router interface connected to ISP1. A floating static route does not automatically detect every upstream ISP failure if the local interface remains up. Additional failure-detection mechanisms, such as IP SLA tracking, can be used in more advanced configurations.

## Technologies Used

- Cisco Packet Tracer
- Cisco IOS CLI
- IPv4
- Static Routing
- Default Routes
- Administrative Distance
- Floating Static Routes
- Network Redundancy

## Files

- `floating-static-routes.pkt` — Cisco Packet Tracer lab topology and configuration.
- `README.md` — Lab description and implementation guide.
