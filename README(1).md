# Stockholm–Malmö Network Lab

A two-site network built in Cisco Packet Tracer for practicing routing, segmentation, and switch security. Stockholm (STH) and Malmö (MMX) connect through a simulated ISP. The exercises follow traffic from the client’s access port to its destination and ask where a connection should succeed, where it should stop, and what evidence the network devices provide.

## Open the lab

Download `Master-v7-Port-Security.pkt` and open it in Cisco Packet Tracer. In the **Logical** workspace, locate the Stockholm and Malmö routers, the ISP, and the access switch `SW-STH-0`. Use **Realtime** for CLI checks and **Simulation** to follow a packet through the topology. Use a working copy for tests that deliberately shut down a port.

## What the project covers

| Area | Lab objective |
| --- | --- |
| Site connectivity | Connect STH and MMX across the ISP and investigate the GRE tunnel. Distinguish basic reachability from evidence that traffic is encrypted. |
| Guest network | Give a guest client an address through DHCP and restrict its routed access with an ACL. The guest exercise uses `8.8.8.8` as the permitted destination in the simulation. |
| Access-port security | Learn one sticky MAC address on a client-facing switch port. If a replacement PC sends traffic using another MAC, the intended violation action is shutdown. |
| Monitoring | Explore centralized syslog from both sites and NTP for comparable timestamps. A port-security event provides a concrete check of logging from switch to server. |

## Walk through the network

### 1. Can the two sites communicate?

From an office PC, ping its default gateway first, then an office endpoint at the other site. If the gateway responds and the remote endpoint does not, check the routes and tunnel state on the site routers.

### 2. Does the guest policy permit and block the intended traffic?

On a guest PC, obtain a DHCP lease and inspect the address, mask, and gateway with `ipconfig`. Try the permitted destination and then an internal office endpoint, using traffic appropriate to the ACL. On the routing device, inspect `show access-lists` for a matching entry and counter change. A timeout alone cannot tell you whether an ACL blocked traffic or the destination was unreachable.

### 3. What happens when someone swaps the PC on a protected port?

1. On `SW-STH-0`, identify a client-facing port and inspect it with `show port-security interface fa0/2` (substitute the actual port).
2. Connect the intended PC and generate traffic. Use `show port-security address` to verify its MAC was learned on that port.
3. Replace the PC on the **same port** with the lab’s test PC and generate traffic again.
4. Inspect the interface’s security status and violation counter. With a one-address limit and shutdown configured, expect a port-security violation and a secure-shutdown state.
5. Reconnect the original PC before recovering the interface with `shutdown` followed by `no shutdown` in interface configuration mode. Confirm that the original PC can communicate again.

### 4. Can the monitoring server explain the event?

For the logging exercise, look for the switch event under **Services → SYSLOG** on the simulated server. Compare the source device and timestamp with the switch’s local log and clock. If the event is visible only on the switch, check its logging destination and reachability to the server.

## Version note

The saved v7 project is the port-security revision. Guest connectivity, tunneling, and monitoring are included here as exercises from the wider project. The checks above describe expected behavior and how to verify it in the copy you open.
