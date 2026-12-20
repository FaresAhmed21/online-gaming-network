# Online Gaming Network

A Local Area Network designed and simulated for multiplayer gaming, built in Cisco Packet Tracer for a CSE366 Computer Networks team project (4 members).

## The problem

Multiplayer gaming on a shared network needs predictable addressing and a place to serve the game's supporting content. The brief was to set up a small LAN for team play: a handful of gaming machines that always get the same addresses, a DNS server so players reach the game site by name, and a web server hosting the game's patches, mods and community pages.

## The design

- **Six gaming PCs** on the same VLAN (VLAN 10), addressed statically from `192.168.1.10` to `192.168.1.15`.
- **DNS server** at `192.168.1.2`, used by all six PCs, resolving the game site name to the web server.
- **Web server** hosting the gaming site, reachable as `game.com`, serving patches, mods and player forums.
- **Static addressing** rather than DHCP, so a player's address is fixed for the whole session and connections stay stable during play.

## What was built

A Packet Tracer topology with the six PCs, the DNS server and the web server, wired into the VLAN and configured through the simulated device interfaces: IP, mask and gateway on each PC, a DNS zone on the DNS server, and an HTTP service on the web server. The work included verifying the DNS resolution from a client and loading the hosted site from a PC in the topology.

## Result

The simulated network works end to end: each PC keeps its static address on VLAN 10, resolves the game site through the DNS server, and loads the web server's page. That gives a stable base for team play and a clear place to add patches, mods and forums, and it scales by extending the same addressing and VLAN scheme.

## Note

This repository documents the project; the Packet Tracer file and the report's screenshots are not published here.
