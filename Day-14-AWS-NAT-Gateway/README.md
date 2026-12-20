# Day 14 · AWS NAT Gateway

## Overview
This practical demonstrates how resources in a private subnet can initiate outbound internet connections without having public IP addresses. The workflow creates a VPC, public and private subnets, an Internet Gateway, route tables, an Elastic IP, a NAT Gateway, and EC2 instances for connectivity testing.

## Learning outcomes
- Understand NAT Gateway functionality.
- Configure appropriate routes.
- Understand private-subnet connectivity.

## Topics
**NAT Gateway · Private subnet · Public subnet · Route tables · Elastic IP · VPC · Internet Gateway · EC2**

## 1. Concepts
- **VPC:** An isolated virtual network in AWS.
- **Public subnet:** A subnet whose route table sends internet-bound traffic to an Internet Gateway. Instances also need public addressing and suitable security rules for direct internet communication.
- **Private subnet:** A subnet without a direct route to an Internet Gateway.
- **Internet Gateway (IGW):** Connects a VPC to the internet for resources with suitable routes and public addressing.
- **NAT Gateway:** Allows private-subnet instances to initiate outbound internet connections. Return traffic is allowed, but unsolicited inbound connections cannot be initiated through the NAT Gateway.
- **Elastic IP:** A static public IPv4 address used by a public NAT Gateway.
- **Route table:** Determines where subnet traffic is sent.

## 2. Example network plan

| Resource | Example |
|---|---|
| VPC | `10.0.0.0/16` |
| Public subnet | `10.0.1.0/24` |
| Private subnet | `10.0.2.0/24` |
| Public default route | `0.0.0.0/0` → IGW |
| Private default route | `0.0.0.0/0` → NAT Gateway |

Traffic path:

```text
Private EC2 → Private route table → NAT Gateway (public subnet)
            → Public route table → Internet Gateway → Internet
```

The NAT Gateway must be placed in the public subnet. That subnet must have a default route to the attached IGW.

## 3. Create a VPC

**AWS Console steps**
1. Open VPC → Your VPCs → Create VPC.
2. Choose **VPC only**.
3. Enter name `Day14-NAT-VPC` and IPv4 CIDR `10.0.0.0/16`.
4. Create the VPC and note its VPC ID.

**AWS CLI alternative** (run in a terminal with AWS CLI configured):
```bash
aws configure
aws ec2 create-vpc --cidr-block 10.0.0.0/16   --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=Day14-NAT-VPC}]'
```
Set the returned ID:
```bash
VPC_ID=vpc-xxxxxxxxxxxxxxxxx
```

## 4. Create public and private subnets

**Console**
1. VPC → Subnets → Create subnet.
2. Select the VPC created above.
3. Create `Day14-Public-Subnet` with `10.0.1.0/24`.
4. Create `Day14-Private-Subnet` with `10.0.2.0/24`.
5. Choose the Availability Zone specified for the lab.
6. Enable auto-assign public IPv4 on the public subnet if a public EC2/bastion instance is required. Do not enable it for the private subnet.

**CLI**
```bash
aws ec2 create-subnet --vpc-id "$VPC_ID" --cidr-block 10.0.1.0/24   --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=Day14-Public-Subnet}]'
aws ec2 create-subnet --vpc-id "$VPC_ID" --cidr-block 10.0.2.0/24   --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=Day14-Private-Subnet}]'
```
Set the returned IDs:
```bash
PUBLIC_SUBNET_ID=subnet-xxxxxxxxxxxxxxxxx
PRIVATE_SUBNET_ID=subnet-yyyyyyyyyyyyyyyyy
```

## 5. Create and attach an Internet Gateway

**Console**
1. VPC → Internet Gateways → Create internet gateway.
2. Name it `Day14-IGW`.
3. Select Actions → Attach to a VPC.
4. Select `Day14-NAT-VPC` and attach.

**CLI**
```bash
aws ec2 create-internet-gateway   --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=Day14-IGW}]'
```
Set the returned ID and attach:
```bash
IGW_ID=igw-xxxxxxxxxxxxxxxxx
aws ec2 attach-internet-gateway --internet-gateway-id "$IGW_ID" --vpc-id "$VPC_ID"
```

## 6. Create the public route table

**Console**
1. VPC → Route Tables → Create route table.
2. Name it `Day14-Public-RT` and select the VPC.
3. Routes → Edit routes → Add route.
4. Destination: `0.0.0.0/0`; target: `Day14-IGW`.
5. Save, then Subnet associations → Edit subnet associations.
6. Select `Day14-Public-Subnet` and save.

**CLI**
```bash
aws ec2 create-route-table --vpc-id "$VPC_ID"   --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=Day14-Public-RT}]'
```
Set `PUBLIC_RT_ID` to the returned route-table ID:
```bash
PUBLIC_RT_ID=rtb-xxxxxxxxxxxxxxxxx
aws ec2 create-route --route-table-id "$PUBLIC_RT_ID"   --destination-cidr-block 0.0.0.0/0 --gateway-id "$IGW_ID"
aws ec2 associate-route-table --route-table-id "$PUBLIC_RT_ID"   --subnet-id "$PUBLIC_SUBNET_ID"
```

## 7. Allocate an Elastic IP and create the NAT Gateway

**Console**
1. VPC → Elastic IPs → Allocate Elastic IP address.
2. VPC → NAT Gateways → Create NAT Gateway.
3. Name it `Day14-NAT-Gateway`.
4. Select `Day14-Public-Subnet`.
5. Select the allocated Elastic IP and create the NAT Gateway.
6. Wait until its state is **Available**.

**CLI**
```bash
aws ec2 allocate-address --domain vpc
```
Set the returned allocation ID:
```bash
EIP_ALLOC_ID=eipalloc-xxxxxxxxxxxxxxxxx
aws ec2 create-nat-gateway --subnet-id "$PUBLIC_SUBNET_ID"   --allocation-id "$EIP_ALLOC_ID"   --tag-specifications 'ResourceType=natgateway,Tags=[{Key=Name,Value=Day14-NAT-Gateway}]'
```
Set the returned NAT Gateway ID:
```bash
NAT_GW_ID=nat-xxxxxxxxxxxxxxxxx
aws ec2 describe-nat-gateways --nat-gateway-ids "$NAT_GW_ID"   --query 'NatGateways[0].State' --output text
```
Continue when the state is `available`.

## 8. Create the private route table and route it through NAT

**Console**
1. VPC → Route Tables → Create route table.
2. Name it `Day14-Private-RT` and select the VPC.
3. Routes → Edit routes → Add route.
4. Destination: `0.0.0.0/0`; target: the NAT Gateway.
5. Save, then Subnet associations → Edit subnet associations.
6. Select `Day14-Private-Subnet` and save.

**CLI**
```bash
aws ec2 create-route-table --vpc-id "$VPC_ID"   --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=Day14-Private-RT}]'
```
Set the returned ID:
```bash
PRIVATE_RT_ID=rtb-yyyyyyyyyyyyyyyyy
aws ec2 create-route --route-table-id "$PRIVATE_RT_ID"   --destination-cidr-block 0.0.0.0/0 --nat-gateway-id "$NAT_GW_ID"
aws ec2 associate-route-table --route-table-id "$PRIVATE_RT_ID"   --subnet-id "$PRIVATE_SUBNET_ID"
```

## 9. Launch EC2 in the private subnet

1. Open EC2 → Instances → Launch instances.
2. Select the Linux AMI and instance type required by the trainer.
3. Choose `Day14-NAT-VPC` and `Day14-Private-Subnet`.
4. Disable public IPv4 auto-assignment.
5. Select a security group with only the required traffic.
6. For access, use AWS Systems Manager Session Manager if configured. Attach an appropriate instance profile for SSM, ensure SSM Agent is available, and allow access to Systems Manager endpoints. The NAT Gateway can provide outbound connectivity to those endpoints.
7. Launch and wait for the instance to pass status checks.

A public EC2 instance in the public subnet is optional for a separate bastion/test role. Restrict SSH access to a trusted source IP; do not expose SSH to everyone.

## 10. Test outbound internet from the private EC2

Connect to the private instance using Session Manager or the trainer-approved private access method. Run these commands **inside the private EC2 terminal**:

```bash
ip route
getent hosts example.com
curl -I https://example.com
```

If `curl` is missing on Amazon Linux:
```bash
sudo dnf install -y curl
```
Older Amazon Linux releases may use `yum`.

A successful HTTP response from `curl` confirms outbound internet access. The private instance does not need a public IP address.

## 11. Verify the setup

- IGW is attached to the correct VPC.
- Public subnet is associated with the public route table.
- Public route table sends `0.0.0.0/0` to the IGW.
- NAT Gateway is in the public subnet, is Available, and has an Elastic IP.
- Private subnet is associated with the private route table.
- Private route table sends `0.0.0.0/0` to the NAT Gateway.
- Private EC2 has no public IPv4 address.
- DNS lookup and outbound HTTPS test succeed from the private EC2.

## 12. Troubleshooting

| Issue | Check |
|---|---|
| Private EC2 has no internet | Private route table association and NAT route target |
| NAT cannot reach internet | NAT is in public subnet; public route table points to IGW |
| NAT still provisioning | Wait until state is Available |
| DNS lookup fails | VPC DNS support/hostnames and instance resolver |
| `curl` times out | Routes, security-group egress, network ACLs and NAT state |
| Session Manager unavailable | SSM Agent, instance profile and endpoint connectivity |

## 13. Cost and cleanup

NAT Gateways incur charges for provisioned time and data processed. Elastic IP charges may also apply. After the lab, follow the trainer's cleanup instructions. When resources are no longer needed: terminate lab EC2 instances, delete the NAT Gateway and wait for deletion, release its Elastic IP, disassociate and delete custom route tables, detach and delete the IGW, delete subnets, and finally delete the VPC. Do not delete shared workshop resources.

## 14. Practical screenshots

Upload your 50 practical screenshots manually into the `screenshots/` folder in the order demonstrated in class. Use descriptive names, for example:

```text
01-create-vpc.png
02-vpc-details.png
03-create-public-subnet.png
04-create-private-subnet.png
05-create-internet-gateway.png
06-attach-internet-gateway.png
07-create-public-route-table.png
08-add-public-route.png
09-associate-public-subnet.png
10-allocate-elastic-ip.png
11-create-nat-gateway.png
12-nat-gateway-available.png
13-create-private-route-table.png
14-add-nat-route.png
15-associate-private-subnet.png
16-launch-private-ec2.png
17-private-ec2-details.png
18-connect-to-private-ec2.png
19-check-ip-route.png
20-test-internet-with-curl.png
```

Continue the numbering through `50` according to your actual screenshots. Add each image to this README with its exact filename. Example:

```markdown
### Step 1 — Create the VPC
![Create VPC](screenshots/01-create-vpc.png)
```

Only describe what the screenshot actually shows.

## 15. What I learned

I learned how to create a VPC with public and private subnets, attach an Internet Gateway, and configure route tables. I understood that a public NAT Gateway is created in a public subnet and uses an Elastic IP. By routing private-subnet traffic through the NAT Gateway, a private EC2 instance can initiate outbound internet connections without having a public IP address.

---
**Day:** 14  
**Topic:** AWS NAT Gateway  
**Practical:** VPC, Internet Gateway, subnets, route tables, NAT Gateway, Elastic IP and EC2 connectivity test
