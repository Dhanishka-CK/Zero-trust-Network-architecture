## The core idea
Traditional networks operate on "trust but verify." Zero Trust flips it to "never trust, always verify." Even a device that's already inside your network gets no free pass — it must authenticate, and its access is strictly limited to only what its role requires. In Packet Tracer, you simulate this using 802.1X port authentication, dynamic VLANs, and ACLs that block lateral movement.

## Mechanism 1 — 802.1X port-based authentication

This is the front door of your Zero Trust setup. Every single switch port runs 802.1X, meaning a device plugging into the network gets nothing until it proves its identity.
The three roles involved are the supplicant (the PC trying to connect), the authenticator (your Cisco 2960 switch), and the authentication server (a RADIUS server configured in Packet Tracer using the AAA Server device). The PC sends its credentials via EAP (Extensible Authentication Protocol) through the switch, the switch forwards it to RADIUS, and RADIUS either grants or denies access.

## Mechanism 2 — Dynamic VLAN assignment

Here's where identity meets network placement. The RADIUS server doesn't just say "allowed" or "denied" — it sends back VLAN attributes along with the accept message. So hruser logs in and RADIUS responds with "authenticated + assign to VLAN 10." financeuser gets "authenticated + assign to VLAN 20." Same physical port, completely different logical network, purely based on who you are.

## Mechanism 3 — ACL-enforced micro-segmentation

Being on VLAN 10 doesn't automatically mean you can reach VLAN 20. This is the part most student projects skip entirely, and where Zero Trust gets its real teeth.
On the Layer 3 switch or router doing inter-VLAN routing, you apply ACLs that explicitly block lateral movement. The key principle: default deny everything between VLANs, then selectively permit only what's needed.

## Mechanism 4 — Jump server as the only cross-VLAN path
Rather than completely isolating every VLAN with no exceptions, you add one controlled crossing point — a bastion host or jump server. Any admin who needs to access multiple VLANs must go through this machine, where every session is logged. This simulates how real enterprises handle privileged access.
Configure the ACLs to permit traffic from each VLAN to only the jump server's IP, not to each other directly. The jump server sits on a management VLAN (VLAN 99) and has one-way permitted access to all resource VLANs.
