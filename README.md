# Three-Branch Bank Network

A simulated bank network in Cisco Packet Tracer. It connects a central branch in Riyadh with branches in Jeddah and Dammam.

![Network topology](images/topology.png)

## Highlights

- Star topology in each branch, joined by serial WAN links
- RIP v2 dynamic routing between the three routers
- HTTP, DNS, FTP and SMTP servers
- An access control list that lets only manager devices reach the file server

## Address plan

| Network | Address | Gateway |
|---|---|---|
| Riyadh LAN | 172.16.1.0/24 | 172.16.1.1 |
| Jeddah LAN | 172.16.2.0/24 | 172.16.2.1 |
| Dammam LAN | 172.16.3.0/24 | 172.16.3.1 |
| File server LAN | 172.16.5.0/24 | 172.16.5.1 |
| Riyadh to Jeddah WAN | 11.0.0.0/30 | |
| Riyadh to Dammam WAN | 12.0.0.0/30 | |

## Problem solved

The access rules had no effect at first, because the file server was on the same LAN as the users and traffic never crossed the router. Moving it to its own network fixed that.

| Learned routes | Ping, Riyadh to Dammam |
|---|---|
| ![Routing table](images/riyadh-routing-table.png) | ![Ping test](images/ping-riyadh-to-dammam.png) |

## Open it

Open `bank-network.pkt` in Cisco Packet Tracer.

## About

Group project (three students) for IT 221, Networks Fundamentals, Princess Nourah bint Abdulrahman University, 2026. My part was the servers, network services and additional features. The bank name in the file is only an example; this is coursework and is not connected to any bank.
