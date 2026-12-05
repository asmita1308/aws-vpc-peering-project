# AWS VPC Peering Project

## Project Overview
This project demonstrates communication between two separate AWS VPCs using VPC Peering.

## AWS Architecture
- **Region:** Asia Pacific (Mumbai) – ap-south-1
- **VPC A:** 10.10.0.0/16
- **VPC B:** 10.20.0.0/16
- **Peering Connection:** ewb-vpc-peering

## EC2 Instances
- **Bastion Host:** Public access for SSH management
- **App-A:** 10.10.2.242 (Private EC2)
- **App-B:** 10.20.1.30 (Private EC2)

## Implementation
1. Created two separate VPCs.
2. Created public and private subnets.
3. Launched EC2 instances.
4. Configured VPC Peering connection.
5. Updated route tables in both VPCs.
6. Configured Security Groups and Network ACLs.
7. Connected to private instances through the Bastion Host.

## Testing & Validation
- SSH connectivity verified.
- App-A to App-B connectivity tested.
- App-B to App-A connectivity tested.
- Ping successful in both directions with 0% packet loss.

## Screenshots
Project implementation screenshots are available in this repository.

## Technologies Used
- AWS VPC
- VPC Peering
- EC2
- Security Groups
- Network ACLs
- Route Tables
- SSH
