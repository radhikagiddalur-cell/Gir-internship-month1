# Day 3 – Amazon S3 (Buckets and Objects)

**Name:** Giddalur Radhika  
**Student ID:** STU-00059  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Date:** 3 December 2026  
**Topic:** Amazon Simple Storage Service (Amazon S3),Buckets and Objects 


## Contents
- [1. What is Amazon S3?](#1-what-is-amazon-s3)
- [2. Uses and characteristics of S3](#2-uses-and-characteristics-of-s3)
- [3. Buckets and objects](#3-buckets-and-objects)
- [4. Namespace options](#4-namespace-options)
- [5. Write Once, Read Many (WORM)](#5-write-once-read-many-worm)
- [6. Access Control Lists (ACLs)](#6-access-control-lists-acls)
- [7. Security and data protection](#7-security-and-data-protection)
- [8. Practical: Bucket Creation](#8-practical-create-a-bucket)
- [9. Upload a file](#9-upload-a-file)
- [10. Check object access and permissions](#10-check-object-access-and-permissions)
- [11. Empty and delete the bucket](#11-empty-and-delete-the-bucket)
- [12. Full practical steps walkthrough](#13-full-practical-screenshot-walkthrough)
- [13. Learning outcomes](#12-learning-outcomes)

## 1. What is Amazon S3?
Amazon S3 stands for **Amazon Simple Storage Service**. It is object-level storage that we access over the internet. Files are stored as objects inside buckets and can be accessed over HTTPS through the AWS Management Console, AWS CLI or API.

S3 is **not a traditional disk**. It is object storage, so we do not install an operating system on it.

## 2. Uses and characteristics of S3
### Uses covered in the presentation and report
- Files and documents
- Logs
- Images and photos
- Videos
- Static websites
- Backups and archives
- Data used for analytics

### Key figures shown in the class 
| Item | Figure / description |
|---|---|
| Designed durability | 11 nines (99.999999999%) |
| Designed availability for S3 Standard | 99.99% |
| Maximum size of one object (as stated in the slides/report) | 50 TB |

## 3. Buckets and objects
The two building blocks of S3 are buckets and objects.

### Bucket
- A bucket is a container for objects.
- A bucket is created in one AWS Region.
- The presentation describes bucket names as globally unique, 3–63 characters long and lowercase.

### Object
- An object contains the data, a unique key and metadata.
- The object key identifies the object within the bucket.
- Folders shown in the console are represented by key prefixes.

Example shown in the presentation:
```text
my-class-bucket-2026/
├── report.pdf
├── photos/cat.jpg
└── logs/2026/app.log
```
Each name (`report.pdf`, `photos/cat.jpg`, and `logs/2026/app.log`) is an object key.

Example Object URL shown in the presentation:
```text
https://my-class-bucket-2026.s3.us-east-1.amazonaws.com/photos/cat.jpg
```

## 4. Namespace options
The presentation introduces **Global Namespace** and **Account Regional Namespace**. The report contains practical screenshots showing the namespace selection and bucket setup for these options.

### Account Regional Namespace
The report documents selecting Account Regional Namespace in the bucket creation flow. Follow the namespace option displayed in the AWS Console for the account and Region being used.

### Global Namespace
The report also documents the Global Namespace selection. The presentation notes that a globally unique bucket name is required for the global namespace.

## 5. Write Once, Read Many (WORM)
WORM stands for **Write Once, Read Many**. It is a storage concept introduced in the presentation. The material names this concept but does not provide a separate hands-on WORM configuration procedure.

## 6. Access Control Lists (ACLs)
ACL stands for **Access Control List**. ACLs are an access-control concept covered in the presentation and practical report. The report includes screenshots of Object Ownership, bucket permissions and object-level ACL settings.

The report shows the **ACLs disabled (recommended)** and **ACLs enabled** choices under Object Ownership. When ACLs are disabled, access is managed through policies; when enabled, ACLs can be used for access control. The exact choices available depend on the bucket configuration.

## 7. Security and data protection
The presentation and report cover the following S3 protection features:

### 7.1 Block Public Access
- Buckets are private by default.
- Block Public Access is on by default for new buckets, as described in the class material.
- Keep it enabled unless a public website or another approved public-access requirement is genuinely needed.

### 7.2 Encryption
- New objects are encrypted by default, as described in the presentation and report.
- Keys can be managed by Amazon S3 or by AWS Key Management Service (AWS KMS).

### 7.3 Access control
- IAM policies define permissions for AWS users and roles.
- Bucket policies define access rules on a bucket.
- The report also includes practical inspection of bucket and object ACL settings.

### 7.4 Versioning
- Versioning is optional.
- It keeps versions of an object in the same bucket.
- It can help recover from overwrites and deletes.

## 8. Practical: Creating an S3 bucket using Account regional name-space
The following practical steps combine the AWS Console walkthrough from the class  report screenshots.

1. Sign in to the AWS Management Console.
2. Search for **S3** and open the Amazon S3 service.
<img width="904" height="426" alt="image" src="https://github.com/user-attachments/assets/2e76da05-eb9e-4628-b848-097c5f21493b" />




3. Select **Create bucket**.
<img width="1600" height="763" alt="image" src="https://github.com/user-attachments/assets/7e9127c0-c841-4065-b2ed-102959a16cd7" />


4. Choose the bucket type and namespace option shown for the exercise.
<img width="904" height="378" alt="image" src="https://github.com/user-attachments/assets/9f6e6d6c-f509-490d-b333-751f58defdc1" />



5. Enter a bucket name that follows the naming rules and is available in the selected namespace.
6. Choose the AWS Region (the presentation gives `us-east-1` as an example).
7. Review Object Ownership and ACL settings.
<img width="904" height="274" alt="image" src="https://github.com/user-attachments/assets/bea3398f-5b99-4129-8502-5d40705461b6" />


8. Keep **Block all public access** enabled for the private-bucket exercise.
9. Review Bucket Versioning.
10. Review Default Encryption.
<img width="904" height="464" alt="image" src="https://github.com/user-attachments/assets/05cfca6d-6596-4c3a-9c67-561bb25404d4" />


11. Review the remaining configuration and select **Create bucket**.

## 9. Upload a file
After creating the bucket, the presentation and report describe this upload flow:
<img width="904" height="296" alt="image" src="https://github.com/user-attachments/assets/78fac0ef-36c5-4ea7-ba48-18810e76c2c9" />

1. Open the newly created bucket.
2. Open the **Objects** tab.
3. Select **Upload**.
4. Select **Add files**.
5. Choose the file from the computer.
6. Select **Upload** to start the upload.
7. Wait for the upload result and return to the Objects list.
8. Verify that the uploaded object is listed in the bucket.

## 10. Check object access and permissions
The class walkthrough asks us to select the uploaded object and choose **Open**. The report notes that the plain Object URL is denied while the bucket is private. This demonstrates that knowing an Object URL does not automatically grant access to a private object.

The practical report also explores:
- The bucket **Permissions** tab.
- Block Public Access settings and the edit/confirmation screens.
- Object Ownership and ACL-related settings.
- Object-level permissions and the save/confirmation flow.
- The object Properties page and Object URL.

## 11. Empty and delete the bucket
The presentation says to clean up by emptying the bucket and then deleting it. The report also contains an “Empty and delete bucket” practical screenshot.

1. Return to the S3 bucket list.
2. Select the test bucket created for the practical.
3. Open the bucket and review its objects.
4. Empty the bucket by removing the objects used for the exercise.
5. Verify that the bucket is empty.
6. Return to the bucket list and select the test bucket.
7. Choose **Delete** and confirm the requested bucket name/action in the console.

> **Cleanup reminder from the presentation:** Stored objects keep incurring charges. Delete only the workshop test resources that are no longer needed. If versioning was enabled, check for retained object versions and delete markers as part of cleanup.


## 12. Full practical step-by-step walkthrough 
## Bucket Creation using Global Namespace Steps:-

### Step 01 – Opening Amazon S3 from the AWS Management Console
The report begins by locating the S3 service from the AWS Console.
<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/49406e0d-04f4-4b02-8d37-60641021dd51" />


### Step 02 – Selecting the bucket namespace option
The screenshot shows the namespace selection area, including the Account Regional Namespace option.
<img width="1034" height="566" alt="image" src="https://github.com/user-attachments/assets/a9328f23-468e-4176-923e-f5dc93ef9b20" />
<img width="904" height="506" alt="image" src="https://github.com/user-attachments/assets/8954c4bf-663b-48ee-890e-29f74394a565" />



### Step 03 – Reviewing Block Public Access and versioning settings
The screenshot records the public-access protection and versioning choices in the bucket configuration.
![Screenshot 03: Reviewing Block Public Access and versioning settings](screenshots/03-aws-s3-practical.png)

### Step 04 – Reviewing bucket permission settings
The bucket Permissions area is opened to inspect the available controls.
<img width="904" height="568" alt="image" src="https://github.com/user-attachments/assets/5c833926-bb55-4bed-b9ca-1a84bbed963e" />

### Step 05 – Create Bucket
<img width="904" height="426" alt="image" src="https://github.com/user-attachments/assets/f82d29d4-5413-4b3c-b3b8-d3a54dccd5e1" />


### Step 6 – Opening the upload workflow
The Upload action is selected to add a file to the bucket.
<img width="904" height="296" alt="image" src="https://github.com/user-attachments/assets/39da6fa7-fa7f-4323-9426-76028c55e213" />


### Step 7 – Selecting a local file for upload
The file selection and upload configuration are shown.
<img width="904" height="198" alt="image" src="https://github.com/user-attachments/assets/02af9852-0809-4d7e-9e36-1a88d2b58603" />


### Step 8 – Checking the upload status
The console displays the upload progress or result.
<img width="904" height="496" alt="image" src="https://github.com/user-attachments/assets/e3ac9393-8288-41b1-b675-9df6f9b1873d" />


### Step 9 – Verifying the uploaded object
The uploaded file is visible in the bucket Objects list.
<img width="904" height="218" alt="image" src="https://github.com/user-attachments/assets/b0836133-dd6b-4d06-a2a5-cf9938ae48ac" />
<img width="1096" height="310" alt="Screenshot 2026-12-19 at 8 15 15 AM" src="https://github.com/user-attachments/assets/6f7f2bb8-b4a3-4d71-8e50-4731adf7a8b9" />


### Step 10 – Opening bucket permissions
The Permissions tab is used to inspect bucket-level access.
<img width="904" height="422" alt="image" src="https://github.com/user-attachments/assets/eba95c81-47ad-4731-9006-4471d84c6f1f" />


### Step 11 – Editing Block Public Access settings
The screenshot shows the Block Public Access configuration interface.
<img width="904" height="314" alt="image" src="https://github.com/user-attachments/assets/31bc5578-6ef2-43cd-9bc2-7736564211b9" />



### Step 12 – Confirming a Block Public Access change
The console asks for confirmation before applying the access-setting change.
<img width="904" height="440" alt="image" src="https://github.com/user-attachments/assets/4e67474d-a7d2-4e86-9109-36461cf6e02f" />


### Step 13 – Opening Object Ownership configuration
The Object Ownership settings are opened for review.
<img width="904" height="398" alt="image" src="https://github.com/user-attachments/assets/2249ee2d-3217-4dc2-af68-2e5ac9dfd3ce" />
<img width="904" height="386" alt="image" src="https://github.com/user-attachments/assets/169aeecd-4b71-4717-ace5-e358cb88c0ca" />


### Step 14 – Reviewing ACL-related options
The screenshot shows the ACL-related configuration and available choices.
<img width="904" height="410" alt="image" src="https://github.com/user-attachments/assets/d294e23f-c69c-465b-8511-ac204b18f3bb" />


### Step 15 – Saving the ACL-related configuration
The configuration is reviewed and saved in the console.
<img width="904" height="482" alt="image" src="https://github.com/user-attachments/assets/b4107344-430d-4a8e-a3cc-85e52602697c" />


### Step 16 – Checking the uploaded object after permission changes
The uploaded object is visible after the permission configuration steps.
<img width="904" height="354" alt="image" src="https://github.com/user-attachments/assets/1640adfa-30e0-4aee-8fd0-887b87fd2da6" />



### Step 17 – Reviewing object-level permission controls,Opening the object ACL editor
The object ACL edit interface is opened and confirming, the console displays the confirmation step for the ACL-related change.
<img width="904" height="324" alt="image" src="https://github.com/user-attachments/assets/925ceb7d-4048-4a46-a990-c3532788d9a2" />


### Step 18 – Saving object permission settings
The object permission configuration is saved.
<img width="904" height="436" alt="image" src="https://github.com/user-attachments/assets/ecc6051b-7a88-45ad-92b2-40f7fa66e974" />


### Step 19 – Checking the successful object permission update
The console displays the result of the object permission operation.
<img width="904" height="420" alt="image" src="https://github.com/user-attachments/assets/f80ec643-3e6e-414f-a5ea-b6b8a16a0447" />


### Step 20 – Viewing object properties and Object URL
The object details page displays object information and its Object URL.
<img width="904" height="544" alt="image" src="https://github.com/user-attachments/assets/d79d4fb3-a2bf-4389-b316-450e8285fb0c" />

<img width="904" height="78" alt="image" src="https://github.com/user-attachments/assets/38686550-8196-4c3b-a805-ec2d92d8f007" />

<img width="904" height="360" alt="image" src="https://github.com/user-attachments/assets/5267da08-3d47-45ea-9911-7af47b440139" />



### Step 21 – Reviewing the bucket list for cleanup
The bucket list is shown as part of the empty-and-delete cleanup activity.
<img width="904" height="374" alt="image" src="https://github.com/user-attachments/assets/d02594ea-156a-4fd7-aada-ff40d0c404fa" />

## 13. Learning outcomes
From the Day 3 presentation and practical session, I learned:
- The meaning and purpose of Amazon S3.
- The difference between object storage and a traditional disk.
- Common uses of S3, including files, logs, images, videos, static websites, backups and analytics data.
- The meaning of buckets, objects, object keys and metadata.
- The Global Namespace and Account Regional Namespace options shown in the class.
- The WORM concept and ACL terminology introduced in the presentation.
- How to create an S3 bucket and review its configuration.
- The purpose of Block Public Access, encryption, access control and versioning.
- How to upload and verify an object.
- How to inspect bucket permissions, object permissions and an Object URL.
- How to empty and delete a test bucket.


## Conclusion
Day 3 introduced Amazon S3, its buckets and objects, namespace options, WORM and ACL terminology, and the security features used to protect stored data. The practical work covered creating a bucket, reviewing its settings, uploading a file, checking access and permissions, viewing object details and cleaning up the test bucket. The 29 report screenshots and the original PPTX and DOCX are included so that the documentation and evidence remain together in this repository.

---
