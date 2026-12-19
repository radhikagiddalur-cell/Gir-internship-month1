# Day 2 – AWS EC2, Spot Instances and Linux Fundamentals 
**Name:** Giddalur Radhika  
**Student ID:** STU-00059   
**Internship:** DevSecOps  
**Organization:** GIR Technologies   
**Date:** 2 December 2026  
**Focus:** EC2 pricing models, Spot Instances, launching an EC2 instance, SSH basics and Linux fundamentals.

---

## 1. Objective

The objective of this session was to understand the Amazon EC2 pricing options, learn how Spot Instances work, launch an EC2 Spot Instance through the AWS Management Console, understand how to connect to a Linux instance using SSH, and practise basic Linux commands and file permissions.

## 2. Introduction to Amazon EC2

Amazon Elastic Compute Cloud (Amazon EC2) provides virtual servers, called instances, in the AWS Cloud. An instance can be configured with an operating system, instance type, storage, key pair and network settings according to the workload.

## 3. EC2 Pricing Models

This class covered four pricing models:

| Pricing model | Description | Important point |
|---|---|---|
| On-Demand | Pay for the compute capacity used, without a long-term commitment. | Not subject to Spot interruptions. The workshop slides note per-second billing for Linux/Ubuntu with a 60-second minimum. |
| Spot | Uses spare AWS capacity at a potentially much lower price. | AWS can interrupt a Spot Instance; the workshop slides note a two-minute interruption notice for stop or terminate. |
| Reserved Instances | A commitment for one or three years. | Payment options covered in class were All Upfront, Partial Upfront and No Upfront. |
| Savings Plans | A commitment to a specified hourly spend for one or three years. | Compute Savings Plans can cover EC2, Fargate and Lambda; EC2 Instance Savings Plans cover EC2. |

The class described potential discounts of up to 90% for Spot and up to 72% for Reserved Instances and Savings Plans. Actual savings depend on AWS pricing, Region, instance type and usage.

## 4. What is an EC2 Spot Instance?

A Spot Instance uses spare EC2 capacity available in AWS. It can reduce compute costs, but capacity is not guaranteed to remain available. For this reason, Spot Instances are suitable for fault-tolerant or interruptible workloads such as testing and batch processing.

### Spot request types discussed in the workshop

- **One-time request:** The default request type covered in the lab. If the instance is interrupted, the instance is terminated and the request closes; it does not automatically request a replacement.
- **Persistent request:** Remains active until it is cancelled or expires. The launch workflow discussed Stop or Hibernate as interruption behaviours. The same instance can resume when capacity becomes available, with EBS data retained, subject to the selected behaviour and AWS requirements.

## 5. Practical: Launch an EC2 Spot Instance

The following steps document the AWS Console workflow demonstrated in the workshop. The screenshots below are from the practical report supplied for this session.

### Step 1 – Open EC2 and start the launch workflow

1. Sign in to the AWS Management Console.
2. Search for **EC2** and open the EC2 service.
3. Choose **Launch instance**.

![EC2 launch page with instance name field](screenshots/01-launch-instance.png)

### Step 2 – Enter an instance name and select Ubuntu

1. In **Name and tags**, enter a name such as `Spot-Instance`.
2. Under **Application and OS Images (AMI)**, select Ubuntu.

![Instance name and Ubuntu selection](screenshots/02-select-ubuntu.png)

### Step 3 – Choose an instance type

1. In the **Instance type** section, select the instance type used for the lab. The workshop example shows `t3.micro`.
2. Check the selected instance type and its pricing/eligibility information before launching.

![Instance type selection](screenshots/03-select-instance-type.png)

### Step 4 – Select a key pair and configure networking

1. Select the existing EC2 key pair that you have access to.
2. Review the network settings.
3. For SSH access, use a security group rule that allows SSH (TCP port 22) only from your own IP address, as covered in the workshop.
4. Keep auto-assign public IP enabled if you need to connect to the instance over the internet.

![Key pair and network settings](screenshots/04-key-pair-and-network.png)

### Step 5 – Review storage and open Advanced details

1. Review the root volume/storage configuration.
2. Expand **Advanced details** to access the purchasing option settings.

![Storage and Advanced details](screenshots/05-storage-and-advanced-details.png)

### Step 6 – Select Spot as the purchasing option

1. Under **Purchasing option**, select **Spot instances**.
2. Keep the request type as **One-time** for the workshop exercise.
3. The maximum price field was shown as optional in the workshop.
4. Review the interruption behaviour and other Spot request options shown in the launch form.

![Spot purchasing option and request settings](screenshots/06-spot-purchasing-option.png)

### Step 7 – Review and launch

1. Review the instance summary, including the AMI, instance type, security group and storage.
2. Confirm the configuration and choose **Launch instance**.

![Review and launch instance](screenshots/07-review-and-launch.png)

### Step 8 – Confirm the launch

The console displays a success message after the launch request is submitted. Check the instance in the EC2 Instances page and wait for its status checks to complete.

![EC2 launch success message](screenshots/08-launch-success.png)

### Step 9 – Verify the instance and Spot request

1. Open **EC2 → Instances** and review the instance state and details.
2. Open **EC2 → Spot Requests** to review the Spot request, request type and state.

![EC2 instance list](screenshots/09-running-instance.png)

![Spot Requests page](screenshots/10-spot-request.png)

## 6. Connecting to an EC2 Linux Instance Using SSH

SSH (Secure Shell) provides an encrypted connection to a remote Linux server. The workshop identified four connection requirements:

- **Private key:** The `.pem` file associated with the selected key pair.
- **Username:** For the Ubuntu AMI used in the workshop, the default username is `ubuntu`.
- **Public IP address:** Obtain the instance's public IPv4 address from the EC2 console.
- **Port:** SSH normally uses TCP port `22`; the instance's security group must allow access from the connecting IP address.

On macOS Terminal, navigate to the folder containing the key file and restrict its permissions:

```bash
cd ~/Downloads
chmod 400 aws.pem
```

Connect using the following command, replacing the example key filename and placeholder IP address with your own values:

```bash
ssh -i aws.pem ubuntu@<public-ip>
```

After a successful connection, the terminal prompt changes to show the remote Ubuntu user and host. Do not upload the `.pem` private key to GitHub or include it in screenshots.

## 7. Linux Commands Covered

### Navigation and file exploration

| Command | Purpose |
|---|---|
| `pwd` | Prints the full path of the current working directory. |
| `ls` | Lists visible files and directories. |
| `ls -a` | Lists all entries, including hidden files. |
| `ls -la` | Displays entries in long format, including permissions and ownership. |
| `cd ..` | Moves to the parent directory. |
| `cd .` | Refers to the current directory. |
| `cd` or `cd ~` | Moves to the user's home directory. |
| `man ls` | Opens the manual page for `ls`; press `q` to exit. |
<img width="1470" height="956" alt="Screenshot 2026-12-19 at 11 47 09 AM" src="https://github.com/user-attachments/assets/0324ed04-a7aa-4b9a-8e71-cf014c38cc71" />
<img width="1470" height="956" alt="Screenshot 2026-12-19 at 11 47 19 AM" src="https://github.com/user-attachments/assets/d39fa7c9-22aa-46e2-95ce-799019cb5e36" />
<img width="877" height="920" alt="Screenshot 2026-12-19 at 11 32 28 AM" src="https://github.com/user-attachments/assets/e2deabb0-1a65-4b41-9184-ba14872f0372" />

Hidden files and directories commonly begin with a dot, for example `.bashrc` and `.ssh`.

### Linux file-system directories

The Linux file system starts at the root directory `/`. The workshop introduced these directories:
<img width="1470" height="956" alt="Screenshot 2026-12-19 at 11 47 30 AM" src="https://github.com/user-attachments/assets/6a112693-beba-4ca4-a4aa-55b3c5956675" />
<img width="1470" height="956" alt="Screenshot 2026-12-19 at 11 49 10 AM" src="https://github.com/user-attachments/assets/77fe8a82-5e03-4313-b4bd-a1d1e7e5b488" />
<img width="1470" height="956" alt="Screenshot 2026-12-19 at 11 48 08 AM" src="https://github.com/user-attachments/assets/1f5ee569-f627-43bc-908e-4eaf14be1d29" />

| Directory | Purpose described in class |
|---|---|
| `/bin` | Essential command binaries, such as `ls`, `cp` and `mv`. |
| `/boot` | Bootloader and kernel-related files. |
| `/dev` | Device files. |
| `/etc` | System-wide configuration files. |
| `/home` | Home directories for regular users, such as `/home/ubuntu`. |
| `/root` | Home directory of the root (superuser) account. |
| `/lib` | Essential shared libraries. |
| `/media` and `/mnt` | Mount points for removable or temporarily mounted filesystems. |
| `/opt` | Optional third-party software. |

### Creating and viewing files

```bash
touch file_name       # Creates an empty file
mkdir folder_name     # Creates a directory
cat file_name         # Displays file contents
```

### Editing with vi/vim

This class introduced the following basic editor actions:

| Key/command | Action |
|---|---|
| `vi file_name` | Opens a file in vi. |
| `i` | Enters Insert mode so text can be typed. |
| `Esc` | Leaves Insert mode and returns to command mode. |
| `:wq` | Saves changes and exits. |
| `:q!` | Exits without saving changes. |

## 8. Linux File Permissions and chmod

Linux permissions specify whether the owner, group and other users can read, write or execute a file or directory.

Example permission string:

```text
-rwxr-xr-x
```

- The first character indicates the type: `d` means directory and `-` means regular file.
- The next three characters represent the owner's permissions.
- The following three represent the group's permissions.
- The final three represent permissions for others.

Permission symbols:

| Symbol | Meaning |
|---|---|
| `r` | Read |
| `w` | Write |
| `x` | Execute |

### Symbolic notation

The workshop covered `u` (user/owner), `g` (group), `o` (others), and the operators `+` (add), `-` (remove) and `=` (set exactly).

```bash
chmod u-x file1
```

This removes execute permission from the file owner.

### Octal notation

| Permission | Value |
|---|---:|
| Read (`r`) | 4 |
| Write (`w`) | 2 |
| Execute (`x`) | 1 |

For example:

```bash
chmod 744 file1
```

This sets `rwx` for the owner, `r--` for the group and `r--` for others.

## 9. Managing and Cleaning Up Spot Instances

The workshop demonstrated checking Spot requests from **EC2 → Spot Requests**. Review the request type and state (for example, open, active, closed or cancelled).

For a persistent Spot request, the cleanup order covered in class is:

1. Cancel the persistent Spot request.
2. Terminate the associated running instance separately.
3. Verify that the request is cancelled and the instance is terminated.

Cancelling a Spot request does not itself stop an already running instance. Terminating an instance without cancelling its persistent request can allow the request to become active again and launch another instance. Check the request state and instance state before finishing the lab.

## 10. Learning Outcomes

By the end of this session, I learned to:

- Differentiate On-Demand, Spot, Reserved Instance and Savings Plans pricing models.
- Explain why Spot Instances are cost-effective and why they can be interrupted.
- Navigate the EC2 launch workflow and select Spot purchasing options.
- Identify the key pair, public IP address, SSH username and port required for an SSH connection.
- Use basic Linux navigation, file and directory commands.
- Understand common Linux file-system directories.
- Read Linux permission strings and use `chmod` with symbolic and octal notation.
- Identify Spot requests and follow the cleanup process discussed in the workshop.

## 11. Conclusion

This session provided practical exposure to Amazon EC2 pricing and Spot Instances. I followed the EC2 launch workflow, reviewed the Spot request configuration and learned the basic process for connecting to an Ubuntu instance using SSH. The Linux section introduced essential commands, file-system navigation, file editing and permission management. The session also highlighted the importance of checking and cleaning up Spot requests and instances to avoid unintended resource usage.

---

**Note:** Screenshots in this folder document the EC2 Spot Instance practical included in my workshop report. The SSH and Linux command sections record the commands and concepts covered in the Day 2 training class.
