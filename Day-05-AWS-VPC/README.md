# AWS VPC and Networking Essentials — Practical Documentation

**Workshop:** GIR Technologies DevSecOps Internship  
**Source alignment:** The uploaded presentation is titled **Day 5 – Amazon VPC and Networking Essentials**. The uploaded report is titled **Report 4 / Period covered: Day 5**, although its topic line says Amazon S3 and its practical screenshots actually document **VPC creation, subnetting, route tables, and EC2 launch**. This README follows the actual VPC content in the presentation and screenshots.  
**Screenshot note:** The report contains **49 embedded practical screenshot images**, all included below. The source does not contain 50 separate embedded images, so no extra/fabricated screenshot has been added.

## 1. What is a network?

A network is a group of connected devices—such as laptops, phones, and servers—that can communicate with one another. Devices are identified using IP addresses. The presentation introduces IPv4 addresses.

## 2. What is Amazon VPC?

Amazon Virtual Private Cloud (VPC) is an isolated virtual network provisioned in an AWS account. It gives a user control over a logically separated network in AWS.

### Core components

- **Subnets:** Smaller network sections inside a VPC. The workshop uses public and private subnets.
- **Route tables (RT):** Rules that guide where network traffic is sent.
- **Internet Gateway (IGW):** A VPC component that provides a route between the VPC and the internet when configured.
- **CIDR blocks:** Classless Inter-Domain Routing notation used to define IP address ranges.

## 3. IPv4 and CIDR

An IPv4 address contains four octets. Each octet has 8 bits and can represent values from 0 to 255. Therefore, IPv4 contains 4 × 8 = 32 bits.

The number of addresses in a CIDR block with prefix `/n` is:

`2^(32 - n)`

Examples from the presentation:

- `/24` contains `2^8 = 256` total addresses. The workshop uses `192.168.0.0/24` as the VPC range.
- `/26` contains `2^6 = 64` total addresses. Each planned subnet uses a `/26` block.
- AWS reserves 5 addresses in each subnet. Therefore, a `/26` subnet has 64 total addresses and 59 usable addresses.
- Address counting rolls over after `.255`: `192.168.0.255` is followed by `192.168.1.0`.

## 4. Subnet plan used in the workshop

The presentation divides one `/24` VPC range into four `/26` subnets across two Availability Zones.

| Subnet | Type | CIDR block | IP range | Availability Zone |
|---|---|---|---|---|
| public-subnet-1 | Public | `192.168.0.0/26` | `192.168.0.0 – 192.168.0.63` | `us-east-1a` |
| public-subnet-2 | Public | `192.168.0.64/26` | `192.168.0.64 – 192.168.0.127` | `us-east-1b` |
| private-subnet-1 | Private | `192.168.0.128/26` | `192.168.0.128 – 192.168.0.191` | `us-east-1a` |
| private-subnet-2 | Private | `192.168.0.192/26` | `192.168.0.192 – 192.168.0.255` | `us-east-1b` |

The base VPC range is `192.168.0.0/24` (256 total addresses). Each `/26` subnet contains 64 total addresses, of which 59 are usable according to the presentation.

## 5. Public and private subnets

### What makes a subnet public?

The presentation describes three configuration requirements:

1. Attach an Internet Gateway to the VPC.
2. Add a default route `0.0.0.0/0` pointing to that Internet Gateway in a route table.
3. Associate the intended public subnet(s) with that route table.

A public subnet is therefore identified by its route table having a default route to an Internet Gateway—not merely by its name.

### Private subnets

- A private subnet has no direct route to an Internet Gateway.
- Instances in the VPC can still communicate over the VPC's local route, subject to security rules.
- The presentation notes that ping also requires ICMP to be allowed in the Security Group.

### Route tables

A route table acts like a direction guide for network traffic. Every route table has a local route for the VPC's address range. The public route table in this lab sends `0.0.0.0/0` to the Internet Gateway.

## 6. Practical lab: Build a custom VPC

> The names and address ranges below follow the presentation. The report screenshots show the AWS Console workflow; some visible resource names and CIDR values in screenshots may differ from the presentation's sample plan. Follow your trainer's assigned values if they differ.

### Step 1 — Open the VPC service

Sign in to the AWS Management Console, search for **VPC**, and open the VPC service. The VPC dashboard provides access to Your VPCs, Subnets, Route tables, and Internet gateways.

### Step 2 — Create the VPC

1. Select **Create VPC**.
2. Choose **VPC only**.
3. Enter the VPC name `myproject-VPC`.
4. Choose manual IPv4 CIDR input and enter `192.168.0.0/24`.
5. Keep the other settings as instructed by the trainer and create the VPC.

### Step 3 — Create and attach an Internet Gateway

1. Open **Internet gateways** and choose **Create internet gateway**.
2. Name it `myproject-IGW`.
3. Create the gateway.
4. Select it, open **Actions**, and choose **Attach to VPC**.
5. Select `myproject-VPC` and attach it.

### Step 4 — Create four subnets

Create two public and two private subnets, using the subnet plan in Section 4. Place the subnets across the two Availability Zones shown in the presentation (`us-east-1a` and `us-east-1b`). For each subnet, select the VPC, enter its subnet name and CIDR block, choose the Availability Zone, and create it.

### Step 5 — Create the public route table

1. Open **Route tables** and choose **Create route table**.
2. Name it `myproject-public-RT`.
3. Select `myproject-VPC`.
4. Create the route table.

### Step 6 — Add the default route to the Internet Gateway

1. Select `myproject-public-RT` and open its **Routes** tab.
2. Choose **Edit routes**.
3. Add destination `0.0.0.0/0`.
4. Set the target to the Internet Gateway `myproject-IGW`.
5. Save the changes.

### Step 7 — Associate the public subnets

1. Open the route table's **Subnet associations** tab.
2. Choose **Edit subnet associations**.
3. Select `public-subnet-1` and `public-subnet-2`.
4. Save the associations.

The private subnets should not be associated with this public route table.

### Step 8 — Launch an Ubuntu EC2 instance in a public subnet

The presentation's lab asks for an Ubuntu instance in `public-subnet-2`, with a public IP enabled and a Security Group allowing SSH and HTTP.

1. Open the **EC2** service and choose **Launch instance**.
2. Enter an instance name (the report screenshots use a sample name).
3. Select an Ubuntu Server AMI.
4. Choose an instance type appropriate to the workshop instructions.
5. Select or create a key pair and keep the private key securely.
6. Under **Network settings**, select the custom VPC and `public-subnet-2`.
7. Enable auto-assign public IP.
8. Configure the Security Group to allow the required SSH and HTTP traffic, following the trainer's rules.
9. Review the storage and other settings, then launch the instance.

### Step 9 — Verify the instance and connect

After the instance reaches the running state, open its connection details. Use the SSH command provided by the EC2 console and the key pair selected during launch. The report includes a screenshot of the EC2 connection page and SSH command. Do not share your private key or expose it in the repository.

## 7. Security and verification reminders

- Keep private subnets separate from the public route table.
- Only allow the inbound traffic required for the lab. Do not leave broad access enabled unnecessarily.
- Keep the EC2 private key private; never commit it to GitHub.
- Verify the route table's default route points to the intended Internet Gateway.
- Verify that only the intended public subnets are associated with the public route table.
- If testing with ping, check that ICMP is allowed in the Security Group, as noted in the presentation.
- AWS Console labels and layouts can change over time; the screenshots are evidence from the uploaded report, not a guarantee that every screen will look identical today.

## 8. Practical screenshots from the report

The following are all 49 image files extracted from the uploaded report, kept as individual files. They are arranged in the order they appear in the document. Each image is linked so it can be viewed directly in the GitHub README.

### Screenshot 01 — Opening the VPC service and dashboard

The report begins by locating the VPC service in the AWS Console and opening the VPC dashboard.

![Screenshot 01](screenshots/01-vpc-practical.png)

### Screenshot 02 — Opening the VPC service and dashboard

The report begins by locating the VPC service in the AWS Console and opening the VPC dashboard.

![Screenshot 02](screenshots/02-vpc-practical.png)

### Screenshot 03 — Creating the custom VPC

The screenshots show the Create VPC workflow, choosing VPC only, entering a VPC name, and setting the IPv4 CIDR range.

![Screenshot 03](screenshots/03-vpc-practical.png)

### Screenshot 04 — Creating the custom VPC

The screenshots show the Create VPC workflow, choosing VPC only, entering a VPC name, and setting the IPv4 CIDR range.

![Screenshot 04](screenshots/04-vpc-practical.png)

### Screenshot 05 — Reviewing VPC settings and creation

These images document the remaining VPC settings and the console confirmation after creation.

![Screenshot 05](screenshots/05-vpc-practical.png)

### Screenshot 06 — Reviewing VPC settings and creation

These images document the remaining VPC settings and the console confirmation after creation.

![Screenshot 06](screenshots/06-vpc-practical.png)

### Screenshot 07 — Opening Internet gateways

The report moves to the Internet gateways section of the VPC console.

![Screenshot 07](screenshots/07-vpc-practical.png)

### Screenshot 08 — Opening Internet gateways

The report moves to the Internet gateways section of the VPC console.

![Screenshot 08](screenshots/08-vpc-practical.png)

### Screenshot 09 — Creating an Internet Gateway

The screenshots show naming and creating an Internet Gateway.

![Screenshot 09](screenshots/09-vpc-practical.png)

### Screenshot 10 — Creating an Internet Gateway

The screenshots show naming and creating an Internet Gateway.

![Screenshot 10](screenshots/10-vpc-practical.png)

### Screenshot 11 — Attaching the Internet Gateway

The report shows selecting the VPC and attaching the Internet Gateway.

![Screenshot 11](screenshots/11-vpc-practical.png)

### Screenshot 12 — Opening Subnets and starting subnet creation

The screenshots show the Subnets section and the Create subnet workflow.

![Screenshot 12](screenshots/12-vpc-practical.png)

### Screenshot 13 — Opening Subnets and starting subnet creation

The screenshots show the Subnets section and the Create subnet workflow.

![Screenshot 13](screenshots/13-vpc-practical.png)

### Screenshot 14 — Configuring subnet details

The images document selecting the VPC, entering subnet names, choosing Availability Zones, and specifying subnet CIDR blocks.

![Screenshot 14](screenshots/14-vpc-practical.png)

### Screenshot 15 — Configuring subnet details

The images document selecting the VPC, entering subnet names, choosing Availability Zones, and specifying subnet CIDR blocks.

![Screenshot 15](screenshots/15-vpc-practical.png)

### Screenshot 16 — Adding the remaining subnets

The report shows adding additional subnet entries and completing the subnet creation workflow.

![Screenshot 16](screenshots/16-vpc-practical.png)

### Screenshot 17 — Adding the remaining subnets

The report shows adding additional subnet entries and completing the subnet creation workflow.

![Screenshot 17](screenshots/17-vpc-practical.png)

### Screenshot 18 — Checking the created subnets

The screenshots show the resulting subnet list in the VPC console.

![Screenshot 18](screenshots/18-vpc-practical.png)

### Screenshot 19 — Checking the created subnets

The screenshots show the resulting subnet list in the VPC console.

![Screenshot 19](screenshots/19-vpc-practical.png)

### Screenshot 20 — Creating the route table

The report opens Route tables and documents creating a route table for the custom VPC.

![Screenshot 20](screenshots/20-vpc-practical.png)

### Screenshot 21 — Naming and selecting the VPC for the route table

The images show the route table name and VPC selection.

![Screenshot 21](screenshots/21-vpc-practical.png)

### Screenshot 22 — Naming and selecting the VPC for the route table

The images show the route table name and VPC selection.

![Screenshot 22](screenshots/22-vpc-practical.png)

### Screenshot 23 — Editing route table routes

The report shows opening the Routes tab and editing route entries.

![Screenshot 23](screenshots/23-vpc-practical.png)

### Screenshot 24 — Editing route table routes

The report shows opening the Routes tab and editing route entries.

![Screenshot 24](screenshots/24-vpc-practical.png)

### Screenshot 25 — Adding the Internet Gateway route

The screenshots show selecting an Internet Gateway target for the default route and saving the route.

![Screenshot 25](screenshots/25-vpc-practical.png)

### Screenshot 26 — Adding the Internet Gateway route

The screenshots show selecting an Internet Gateway target for the default route and saving the route.

![Screenshot 26](screenshots/26-vpc-practical.png)

### Screenshot 27 — Verifying route entries

The report shows the route table after the route configuration.

![Screenshot 27](screenshots/27-vpc-practical.png)

### Screenshot 28 — Verifying route entries

The report shows the route table after the route configuration.

![Screenshot 28](screenshots/28-vpc-practical.png)

### Screenshot 29 — Associating subnets with the route table

The images show opening Subnet associations and selecting the intended public subnets.

![Screenshot 29](screenshots/29-vpc-practical.png)

### Screenshot 30 — Associating subnets with the route table

The images show opening Subnet associations and selecting the intended public subnets.

![Screenshot 30](screenshots/30-vpc-practical.png)

### Screenshot 31 — Saving subnet associations

The report shows saving and confirming the subnet associations.

![Screenshot 31](screenshots/31-vpc-practical.png)

### Screenshot 32 — Opening EC2

The practical workflow moves to the EC2 service to launch a virtual machine.

![Screenshot 32](screenshots/32-vpc-practical.png)

### Screenshot 33 — Opening EC2

The practical workflow moves to the EC2 service to launch a virtual machine.

![Screenshot 33](screenshots/33-vpc-practical.png)

### Screenshot 34 — Starting the EC2 launch wizard

The screenshots show selecting Launch instance and entering the instance name.

![Screenshot 34](screenshots/34-vpc-practical.png)

### Screenshot 35 — Starting the EC2 launch wizard

The screenshots show selecting Launch instance and entering the instance name.

![Screenshot 35](screenshots/35-vpc-practical.png)

### Screenshot 36 — Choosing the Ubuntu AMI

The report shows selecting Ubuntu from the available machine images.

![Screenshot 36](screenshots/36-vpc-practical.png)

### Screenshot 37 — Choosing the Ubuntu AMI

The report shows selecting Ubuntu from the available machine images.

![Screenshot 37](screenshots/37-vpc-practical.png)

### Screenshot 38 — Selecting instance type and key pair

The images show the instance type section and key pair selection.

![Screenshot 38](screenshots/38-vpc-practical.png)

### Screenshot 39 — Selecting instance type and key pair

The images show the instance type section and key pair selection.

![Screenshot 39](screenshots/39-vpc-practical.png)

### Screenshot 40 — Configuring EC2 network settings

The report shows editing network settings and selecting the custom VPC.

![Screenshot 40](screenshots/40-vpc-practical.png)

### Screenshot 41 — Selecting the public subnet

The screenshots show choosing the public subnet for the EC2 instance.

![Screenshot 41](screenshots/41-vpc-practical.png)

### Screenshot 42 — Selecting the public subnet

The screenshots show choosing the public subnet for the EC2 instance.

![Screenshot 42](screenshots/42-vpc-practical.png)

### Screenshot 43 — Enabling a public IP

The report shows enabling auto-assign public IP for the instance.

![Screenshot 43](screenshots/43-vpc-practical.png)

### Screenshot 44 — Enabling a public IP

The report shows enabling auto-assign public IP for the instance.

![Screenshot 44](screenshots/44-vpc-practical.png)

### Screenshot 45 — Reviewing storage and launching

The final launch settings and Launch instance action are shown.

![Screenshot 45](screenshots/45-vpc-practical.png)

### Screenshot 46 — Reviewing storage and launching

The final launch settings and Launch instance action are shown.

![Screenshot 46](screenshots/46-vpc-practical.png)

### Screenshot 47 — Confirming instance launch

The report shows the successful launch notification and the instance list.

![Screenshot 47](screenshots/47-vpc-practical.png)

### Screenshot 48 — Confirming instance launch

The report shows the successful launch notification and the instance list.

![Screenshot 48](screenshots/48-vpc-practical.png)

### Screenshot 49 — Opening EC2 connection details

The last practical screenshots show the instance connection page and SSH connection instructions.

![Screenshot 49](screenshots/49-vpc-practical.png)

## 9. Source files

The `reference-material/` folder contains the original uploaded PowerPoint and Word report for reference. The PowerPoint is retained unchanged so its diagrams and any visual content not represented as selectable text are preserved. The screenshots folder contains the individual practical images extracted from the report.

## 10. Cleanup

When the lab is complete, follow your trainer's cleanup instructions. Review the EC2 instance and networking resources created for the exercise before deleting anything. Remove only workshop resources that are no longer needed and that you are authorized to delete.
