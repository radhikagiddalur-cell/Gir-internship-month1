# Day 14 - AWS NAT Gateway

**Name:** Giddalur Radhika   
**ID:** STU-00059  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topic:** AWS NAT Gateway  
**Practical:** VPC, Internet Gateway, subnets, route tables, NAT Gateway, Elastic IP and EC2 connectivity test


## 1. Introduction

A NAT Gateway (Network Address Translation Gateway) is an AWS service that allows resources in a private subnet to access the internet or other external services without allowing direct incoming internet connections to those resources.

It helps private EC2 instances download updates, access external APIs, and communicate with internet services while keeping them inaccessible through direct public internet connections.

## 2. What is a VPC?

A Virtual Private Cloud (VPC) is a logically isolated virtual network in AWS where we can launch and manage AWS resources such as EC2 instances.

It allows us to configure IP address ranges, subnets, route tables, and gateways according to our networking requirements.

## 3. Public Subnet

A public subnet is a subnet that has a route to an Internet Gateway through its associated route table.

Resources in a public subnet can communicate with the internet when they have the required public IP address and security group and network ACL permissions.

## 4. Private Subnet

A private subnet is a subnet that does not have a direct route to an Internet Gateway.

Resources inside a private subnet are not directly accessible from the public internet. They can use a NAT Gateway to initiate outbound internet connections.

## 5. Internet Gateway (IGW)

An Internet Gateway is an AWS component that allows communication between resources in a VPC and the public internet.

It is attached to a VPC and is generally used by resources in public subnets.

## 6. NAT Gateway

A NAT Gateway allows instances in private subnets to initiate connections to the internet without exposing those instances to direct inbound internet connections.

It is created in a public subnet and uses an Elastic IP address for internet communication.

## 7. Elastic IP

An Elastic IP is a static public IPv4 address provided by AWS. It can be associated with a NAT Gateway to provide a consistent public IP address for outbound communication.

## 8. Route Tables

A route table contains rules that determine where network traffic from a subnet should be directed.

In this practical:

- **Public Route Table:** Uses the Internet Gateway as the target for internet-bound traffic.
- **Private Route Table:** Uses the NAT Gateway as the target for internet-bound traffic.

## 9. Internet Gateway vs NAT Gateway

| Internet Gateway | NAT Gateway |
|---|---|
| Allows communication between a VPC and the internet. | Allows private subnet resources to access the internet. |
| Used by public subnets. | Used by private subnets. |
| Attached to a VPC. | Created inside a public subnet. |
| Supports inbound and outbound internet communication when routing and security rules allow it. | Provides outbound connectivity for private resources. |

## 10. Practical Implementation :-

### Step 1: Creating a VPC

Opened the AWS VPC console and created a new Virtual Private Cloud (VPC). This VPC acts as the main network environment for the public and private resources.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/9c8f56e8-611c-416f-ac4f-ecaa42c60b75" />

<img width="904" height="404" alt="image" src="https://github.com/user-attachments/assets/3cfcde50-ec25-4e05-9c91-5ee5e44c4787" />

<img width="904" height="434" alt="image" src="https://github.com/user-attachments/assets/deaa0456-f325-4f13-ab55-975256394943" />

<img width="904" height="510" alt="image" src="https://github.com/user-attachments/assets/f887b454-c7ba-45a3-ba8e-c5ff53096966" />

<img width="904" height="368" alt="image" src="https://github.com/user-attachments/assets/a426120b-6167-44e2-aea0-4e0cde9b7897" />

<img width="904" height="564" alt="image" src="https://github.com/user-attachments/assets/83e3e087-7cd6-4934-98e3-cb1cc16ec677" />

<img width="904" height="456" alt="image" src="https://github.com/user-attachments/assets/ed56b2c6-9f47-4d80-9806-b005eb4017c3" />


### Step 2: Creating an Internet Gateway

Created an Internet Gateway from the VPC console. It is required to establish internet connectivity for resources in the public subnet.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/7815ed34-aec9-4004-8e97-a44affeaddad" />

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/2b7eea54-04b2-4d08-967e-4cf9a1a4e042" />


### Step 3: Attaching Internet Gateway to VPC

Attached the newly created Internet Gateway to the VPC so that the VPC could communicate with the internet through it.

<img width="904" height="296" alt="image" src="https://github.com/user-attachments/assets/88ae3634-833a-4503-be60-1050ecfd70ea" />

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/07aad7b9-e200-46ba-a488-ead5d40eb204" />


### Step 4: Creating a Public Subnet

Created a public subnet inside the VPC. This subnet is intended to host resources that require direct internet connectivity.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/cf5b44f5-77bb-4837-ae29-d03afcc1e4b7" />

<img width="904" height="458" alt="image" src="https://github.com/user-attachments/assets/62cdf8ac-4f00-4807-9c05-3ad8a14a1b8c" />


### Step 5: Creating a Private Subnet

Created another subnet inside the same VPC to host resources that should not have direct internet access.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/f9861494-aba2-46c5-b7cd-ebec255ae1eb" />

<img width="904" height="282" alt="image" src="https://github.com/user-attachments/assets/b466ae84-b07a-4d48-a79e-e3c1fd24c32c" />


### Step 6: Creating a Public Route Table

Created a separate route table for the public subnet to control its network traffic.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/9888ba9e-710c-461b-a884-2a074dc1058c" />

<img width="904" height="354" alt="image" src="https://github.com/user-attachments/assets/fbf0a750-31c7-4727-b143-2da5f7069a32" />

### Step 7: Configuring the Public Route Table

Added a route with the Internet Gateway as the target to allow internet-bound traffic from the public subnet.

<img width="904" height="384" alt="image" src="https://github.com/user-attachments/assets/d6ebb920-910c-4324-ae0a-a5c9ea460fc1" />

<img width="904" height="436" alt="image" src="https://github.com/user-attachments/assets/47b10adb-9280-41e0-8bef-079ebac636c5" />

### Step 8: Associating the Public Subnet

Associated the public subnet with the public route table so that the subnet could use the configured Internet Gateway route.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/885bfb96-b466-4600-9b42-f8193cfe692e" />

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/5dcc76e2-f414-4d57-85ae-cec747214e5b" />

### Step 9: Creating a Private Route Table

Created a separate route table for the private subnet. This route table is used to control traffic from private resources.

<img width="904" height="380" alt="image" src="https://github.com/user-attachments/assets/2edba6a4-7c04-4494-bf22-392c1f15700f" />

<img width="904" height="428" alt="image" src="https://github.com/user-attachments/assets/497c5097-8685-4321-800e-aafd75b9415f" />

<img width="904" height="300" alt="image" src="https://github.com/user-attachments/assets/74a9ca26-99e2-4031-9fc2-f83a2a160d9e" />

### Step 10: Creating a NAT Gateway

Created a NAT Gateway in the public subnet and allocated an Elastic IP address to it. The NAT Gateway provides outbound internet connectivity to resources in the private subnet.

<img width="904" height="294" alt="image" src="https://github.com/user-attachments/assets/1ba718ab-1659-4ef4-a61a-28205870ac61" />

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/32dc9b28-b850-44e9-90b7-4f4db8d7045d" />

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/09440ba7-7aa9-4c43-a1c8-20c0b404efbb" />

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/bd1f7225-3a9b-4d94-b1af-464fe4516e17" />


### Step 11: Configuring the Private Route Table

Added a route in the private route table with the NAT Gateway as the target. This allows private subnet resources to send internet-bound traffic through the NAT Gateway.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/046bc65a-8dc0-486c-b5d5-2b90a7990680" />

### Step 12: Associating the Private Subnet

Associated the private subnet with the private route table so that the resources inside it could use the NAT Gateway route for outbound internet connectivity.

<img width="904" height="398" alt="image" src="https://github.com/user-attachments/assets/66ee76ec-fe80-417b-99f8-8360995fc810" />




### Step 13: Launching a Public EC2 Instance

Created an EC2 instance inside the public subnet. This instance was used to verify public subnet connectivity and to connect to the private instance.

<img width="904" height="330" alt="image" src="https://github.com/user-attachments/assets/d7960687-3236-4635-a7f8-800e673b4619" />

<img width="904" height="366" alt="image" src="https://github.com/user-attachments/assets/88a218e7-c109-464f-843a-9f9d46b89cb1" />

<img width="904" height="532" alt="image" src="https://github.com/user-attachments/assets/aaeadd5b-1471-456d-bb4b-ac83ecd0c475" />

<img width="904" height="456" alt="image" src="https://github.com/user-attachments/assets/c4d728e3-4284-46c0-b716-d8838b29eb5d" />

<img width="904" height="480" alt="image" src="https://github.com/user-attachments/assets/eabcb2bf-6114-469d-8ada-aca0f3995821" />


### Step 14: Launching a Private EC2 Instance

Created another EC2 instance inside the private subnet. This instance was configured to use the NAT Gateway for outbound internet connectivity.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/0e0c6e80-c94a-4d13-b50f-f0afc0858e82" />


<img width="904" height="422" alt="image" src="https://github.com/user-attachments/assets/b090e30f-2c90-4d35-a3f1-51f83ffbc2fc" />


### Step 15: Connecting to the Public EC2 Instance

Opened Git Bash and connected to the public EC2 instance using the PEM key. After successful connection, the Ubuntu terminal was displayed with the private IP address `10.0.0.124`.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/54c63ccb-776c-4bc6-96fb-7b2236405413" />



### Step 16: Testing Internet Connectivity from Public EC2

Executed the `ping google.com` command from the public EC2 instance. The successful response confirmed that the public instance could access the internet.


<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/5543dfc2-2ac5-4dc8-b914-cb9d872cae32" />

**Command:**
```bash
ping google.com
```



### Step 17: Preparing the PEM Key for Private EC2 Connection

Opened another Git Bash terminal and used the following commands to view, create, and check the permissions of the PEM key file.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/d1a77785-e1b9-4804-a1f1-5543fccf22e2" />

**Commands:**
```bash
cat AWS.pem
nano AWS.pem
ls -l AWS.pem
```

The key content was copied into the file so it could be used to establish an SSH connection to the private EC2 instance.



### Step 18: Connecting to the Private EC2 Instance

Used the PEM key to establish an SSH connection to the private EC2 instance. After connecting successfully, the Ubuntu terminal displayed the private IP address `10.0.0.140`.

<img width="904" height="510" alt="image" src="https://github.com/user-attachments/assets/cd49c348-f4cb-43db-b05c-edcd7c38bb03" />



### Step 19: Testing Internet Connectivity from Private EC2

Executed the `ping google.com` command from the private EC2 instance. The successful response demonstrated that the private instance could access the internet through the NAT Gateway.

**Command:**
```bash
ping google.com
```
<img width="1470" height="757" alt="Screenshot 2026-12-17 at 8 05 41 PM" src="https://github.com/user-attachments/assets/4a8f0daf-0cf5-4851-a7c6-85feb2f7bd15" />


## 11. How the Network Works

The network configuration created during this practical can be understood as follows:

**Public EC2 Instance:**

Internet → Internet Gateway → Public Subnet → Public EC2 Instance

**Private EC2 Instance:**

Private EC2 Instance → Private Route Table → NAT Gateway → Internet Gateway → Internet

The NAT Gateway allows the private EC2 instance to initiate outbound internet connections while preventing unsolicited inbound connections from the internet.

## 12. Conclusion

In this session, I learned how to configure AWS networking using a VPC, public and private subnets, Internet Gateway, NAT Gateway, Elastic IP, and route tables. I created separate public and private EC2 instances and tested their internet connectivity.

The practical helped me understand how a NAT Gateway provides outbound internet access to private subnet resources while maintaining network isolation and improving security.


## Overview
This practical demonstrates how resources in a private subnet can initiate outbound internet connections without having public IP addresses. The workflow creates a VPC, public and private subnets, an Internet Gateway, route tables, an Elastic IP, a NAT Gateway, and EC2 instances for connectivity testing.

## Learning outcomes
- Understand NAT Gateway functionality.
- Configure appropriate routes.
- Understand private-subnet connectivity.


##  Concepts
- **VPC:** An isolated virtual network in AWS.
- **Public subnet:** A subnet whose route table sends internet-bound traffic to an Internet Gateway. Instances also need public addressing and suitable security rules for direct internet communication.
- **Private subnet:** A subnet without a direct route to an Internet Gateway.
- **Internet Gateway (IGW):** Connects a VPC to the internet for resources with suitable routes and public addressing.
- **NAT Gateway:** Allows private-subnet instances to initiate outbound internet connections. Return traffic is allowed, but unsolicited inbound connections cannot be initiated through the NAT Gateway.
- **Elastic IP:** A static public IPv4 address used by a public NAT Gateway.
- **Route table:** Determines where subnet traffic is sent.

##  Example network plan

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

##  Create a VPC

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

##  Create public and private subnets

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

##  Create and attach an Internet Gateway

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

##  Create the public route table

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

##  Allocate an Elastic IP and create the NAT Gateway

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

##  Create the private route table and route it through NAT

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

##  Launch EC2 in the private subnet

1. Open EC2 → Instances → Launch instances.
2. Select the Linux AMI and instance type required by the trainer.
3. Choose `Day14-NAT-VPC` and `Day14-Private-Subnet`.
4. Disable public IPv4 auto-assignment.
5. Select a security group with only the required traffic.
6. For access, use AWS Systems Manager Session Manager if configured. Attach an appropriate instance profile for SSM, ensure SSM Agent is available, and allow access to Systems Manager endpoints. The NAT Gateway can provide outbound connectivity to those endpoints.
7. Launch and wait for the instance to pass status checks.

A public EC2 instance in the public subnet is optional for a separate bastion/test role. Restrict SSH access to a trusted source IP; do not expose SSH to everyone.

##  Test outbound internet from the private EC2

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

##  Verify the setup

- IGW is attached to the correct VPC.
- Public subnet is associated with the public route table.
- Public route table sends `0.0.0.0/0` to the IGW.
- NAT Gateway is in the public subnet, is Available, and has an Elastic IP.
- Private subnet is associated with the private route table.
- Private route table sends `0.0.0.0/0` to the NAT Gateway.
- Private EC2 has no public IPv4 address.
- DNS lookup and outbound HTTPS test succeed from the private EC2.

##  Troubleshooting

| Issue | Check |
|---|---|
| Private EC2 has no internet | Private route table association and NAT route target |
| NAT cannot reach internet | NAT is in public subnet; public route table points to IGW |
| NAT still provisioning | Wait until state is Available |
| DNS lookup fails | VPC DNS support/hostnames and instance resolver |
| `curl` times out | Routes, security-group egress, network ACLs and NAT state |
| Session Manager unavailable | SSM Agent, instance profile and endpoint connectivity |

##  Cost and cleanup

NAT Gateways incur charges for provisioned time and data processed. Elastic IP charges may also apply. After the lab, follow the trainer's cleanup instructions. When resources are no longer needed: terminate lab EC2 instances, delete the NAT Gateway and wait for deletion, release its Elastic IP, disassociate and delete custom route tables, detach and delete the IGW, delete subnets, and finally delete the VPC. Do not delete shared workshop resources.

##  Practical screenshots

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

##  What I learned

I learned how to create a VPC with public and private subnets, attach an Internet Gateway, and configure route tables. I understood that a public NAT Gateway is created in a public subnet and uses an Elastic IP. By routing private-subnet traffic through the NAT Gateway, a private EC2 instance can initiate outbound internet connections without having a public IP address.

---
