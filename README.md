# AWS VPC Peering Project

## Project Overview
This project demonstrates secure communication between two separate AWS VPCs using VPC Peering.

## AWS Services Used
- Amazon VPC
- Amazon EC2
- VPC Peering
- Route Tables
- Security Groups
- Network ACLs
- Bastion Host

## Architecture
- **VPC A:** `10.10.0.0/16`
- **VPC B:** `10.20.0.0/16`
- **Bastion Host:** Public subnet in VPC A
- **App-A:** Private subnet in VPC A
- **App-B:** Private subnet in VPC B

## Implementation Steps
1. Created two separate VPCs.
2. Created public and private subnets.
3. Launched a Bastion Host and two private EC2 instances.
4. Established VPC Peering between VPC A and VPC B.
5. Updated route tables on both VPCs.
6. Configured Security Groups and Network ACLs.
7. Connected to private instances through the Bastion Host.
8. Verified connectivity between App-A and App-B.

## Testing Results
- VPC Peering status: Active
- Bastion to App-A SSH: Successful
- App-A to App-B SSH: Successful
- App-A to App-B Ping: Successful
- App-B to App-A Ping: Successful

## Project Outcome
Successfully established private network communication between two AWS VPCs using VPC Peering.

## Author
Asmita
