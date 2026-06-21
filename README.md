# 1. What Problem Are We Solving?

## In a traditional network:

Once a user enters the network, they can often access many internal resources.

This is dangerous because:

An attacker can move from one department to another.
Malware can spread across departments.
Internal users may access unauthorized data.

This is called lateral movement.

# 2. What is Zero Trust?

## Traditional Security:

Trust first → Verify later

## Zero Trust:

Never Trust → Always Verify

Every user must:

Authenticate
Be authorized
Access only what they need

Even if they are already inside the network.

# 3. Network Design
<img width="383" height="361" alt="image" src="https://github.com/user-attachments/assets/55b1dade-0316-40de-ba95-04d8267d99e2" />

## 4. VLAN Segmentation
# What is a VLAN?

A VLAN is a logical network inside a switch.

Instead of everyone being in one network:

All PCs

↓

192.168.1.x

We separated departments.

HR

VLAN 10

Network: 192.168.10.0/24

Gateway: 192.168.10.1


Finance

VLAN 20

Network: 192.168.20.0/24

Gateway: 192.168.20.1


IT

VLAN 30

Network: 192.168.30.0/24

Gateway: 192.168.30.1


Guest

VLAN 40

Network: 192.168.40.0/24

Gateway: 192.168.40.1


Management

VLAN 99

Network: 192.168.99.0/24

Gateway: 192.168.99.1

