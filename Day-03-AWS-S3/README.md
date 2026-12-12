# Day 3 – Amazon S3 (Buckets and Objects)

**Workshop:** GIR Technologies – DevSecOps Internship  
**Day:** 3  
**Topic:** Amazon Simple Storage Service (Amazon S3)  
**Practical evidence:** 29 screenshots from the Day 3 report

> This documentation brings together the topics from all 8 slides of the Day 3 presentation and the written explanations and practical evidence from the Day 3 report. The original PPTX and DOCX are also retained in `reference-material/`.

## Contents
- [1. What is Amazon S3?](#1-what-is-amazon-s3)
- [2. Uses and characteristics of S3](#2-uses-and-characteristics-of-s3)
- [3. Buckets and objects](#3-buckets-and-objects)
- [4. Namespace options](#4-namespace-options)
- [5. Write Once, Read Many (WORM)](#5-write-once-read-many-worm)
- [6. Access Control Lists (ACLs)](#6-access-control-lists-acls)
- [7. Security and data protection](#7-security-and-data-protection)
- [8. Practical: create a bucket](#8-practical-create-a-bucket)
- [9. Upload a file](#9-upload-a-file)
- [10. Check object access and permissions](#10-check-object-access-and-permissions)
- [11. Empty and delete the bucket](#11-empty-and-delete-the-bucket)
- [12. Learning outcomes](#12-learning-outcomes)
- [13. Full practical screenshot walkthrough](#13-full-practical-screenshot-walkthrough)
- [14. Source files](#14-source-files)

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

### Key figures shown in the class material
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

## 8. Practical: create an S3 bucket
The following practical steps combine the AWS Console walkthrough from the presentation with the report screenshots.

1. Sign in to the AWS Management Console.
<img width="904" height="426" alt="image" src="https://github.com/user-attachments/assets/e4eaca27-40ad-4330-9c3f-4a4f3313a2a8" />

2. Search for **S3** and open the Amazon S3 service.
3. Select **Create bucket**.
4. Choose the bucket type and namespace option shown for the exercise.
5. Enter a bucket name that follows the naming rules and is available in the selected namespace.
6. Choose the AWS Region (the presentation gives `us-east-1` as an example).
7. Review Object Ownership and ACL settings.
8. Keep **Block all public access** enabled for the private-bucket exercise.
9. Review Bucket Versioning.
10. Review Default Encryption.
11. Review the remaining configuration and select **Create bucket**.

## 9. Upload a file
After creating the bucket, the presentation and report describe this upload flow:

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

## 12. Learning outcomes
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

## 13. Full practical screenshot walkthrough
The following are **all 29 practical screenshots** extracted from the Day 3 report. They are kept in the report image order and placed alongside the corresponding procedure topics. The screenshot files are stored in `screenshots/`.

### Screenshot 01 – Opening Amazon S3 from the AWS Management Console
The report begins by locating the S3 service from the AWS Console.
![Screenshot 01: Opening Amazon S3 from the AWS Management Console](screenshots/01-aws-s3-practical.png)

### Screenshot 02 – Selecting the bucket namespace option
The screenshot shows the namespace selection area, including the Account Regional Namespace option.
![Screenshot 02: Selecting the bucket namespace option](screenshots/02-aws-s3-practical.png)

### Screenshot 03 – Reviewing Block Public Access and versioning settings
The screenshot records the public-access protection and versioning choices in the bucket configuration.
![Screenshot 03: Reviewing Block Public Access and versioning settings](screenshots/03-aws-s3-practical.png)

### Screenshot 04 – Reviewing bucket permission settings
The bucket Permissions area is opened to inspect the available controls.
![Screenshot 04: Reviewing bucket permission settings](screenshots/04-aws-s3-practical.png)

### Screenshot 05 – Opening Object Ownership settings
The Object Ownership configuration is reviewed.
![Screenshot 05: Opening Object Ownership settings](screenshots/05-aws-s3-practical.png)

### Screenshot 06 – Reviewing bucket creation configuration
The screenshot continues the bucket setup and configuration review.
![Screenshot 06: Reviewing bucket creation configuration](screenshots/06-aws-s3-practical.png)

### Screenshot 07 – Reviewing bucket configuration before creation
The remaining bucket settings are checked before creating the bucket.
![Screenshot 07: Reviewing bucket configuration before creation](screenshots/07-aws-s3-practical.png)

### Screenshot 08 – Confirming the bucket creation result
The console displays the bucket creation result.
![Screenshot 08: Confirming the bucket creation result](screenshots/08-aws-s3-practical.png)

### Screenshot 09 – Opening the created bucket
The created bucket is selected from the S3 bucket list.
![Screenshot 09: Opening the created bucket](screenshots/09-aws-s3-practical.png)

### Screenshot 10 – Viewing the bucket contents
The Objects area is opened to inspect the bucket contents.
![Screenshot 10: Viewing the bucket contents](screenshots/10-aws-s3-practical.png)

### Screenshot 11 – Opening the upload workflow
The Upload action is selected to add a file to the bucket.
![Screenshot 11: Opening the upload workflow](screenshots/11-aws-s3-practical.png)

### Screenshot 12 – Selecting a local file for upload
The file selection and upload configuration are shown.
![Screenshot 12: Selecting a local file for upload](screenshots/12-aws-s3-practical.png)

### Screenshot 13 – Checking the upload status
The console displays the upload progress or result.
![Screenshot 13: Checking the upload status](screenshots/13-aws-s3-practical.png)

### Screenshot 14 – Verifying the uploaded object
The uploaded file is visible in the bucket Objects list.
![Screenshot 14: Verifying the uploaded object](screenshots/14-aws-s3-practical.png)

### Screenshot 15 – Opening bucket permissions
The Permissions tab is used to inspect bucket-level access.
![Screenshot 15: Opening bucket permissions](screenshots/15-aws-s3-practical.png)

### Screenshot 16 – Editing Block Public Access settings
The screenshot shows the Block Public Access configuration interface.
![Screenshot 16: Editing Block Public Access settings](screenshots/16-aws-s3-practical.png)

### Screenshot 17 – Confirming a Block Public Access change
The console asks for confirmation before applying the access-setting change.
![Screenshot 17: Confirming a Block Public Access change](screenshots/17-aws-s3-practical.png)

### Screenshot 18 – Opening Object Ownership configuration
The Object Ownership settings are opened for review.
![Screenshot 18: Opening Object Ownership configuration](screenshots/18-aws-s3-practical.png)

### Screenshot 19 – Reviewing ACL-related options
The screenshot shows the ACL-related configuration and available choices.
![Screenshot 19: Reviewing ACL-related options](screenshots/19-aws-s3-practical.png)

### Screenshot 20 – Saving the ACL-related configuration
The configuration is reviewed and saved in the console.
![Screenshot 20: Saving the ACL-related configuration](screenshots/20-aws-s3-practical.png)

### Screenshot 21 – Checking the uploaded object after permission changes
The uploaded object is visible after the permission configuration steps.
![Screenshot 21: Checking the uploaded object after permission changes](screenshots/21-aws-s3-practical.png)

### Screenshot 22 – Reviewing object-level permission controls
The object-level access settings are inspected.
![Screenshot 22: Reviewing object-level permission controls](screenshots/22-aws-s3-practical.png)

### Screenshot 23 – Opening the object ACL editor
The object ACL edit interface is opened.
![Screenshot 23: Opening the object ACL editor](screenshots/23-aws-s3-practical.png)

### Screenshot 24 – Confirming the object ACL change
The console displays the confirmation step for the ACL-related change.
![Screenshot 24: Confirming the object ACL change](screenshots/24-aws-s3-practical.png)

### Screenshot 25 – Reviewing the object permission configuration
The object permission controls and selected options are reviewed.
![Screenshot 25: Reviewing the object permission configuration](screenshots/25-aws-s3-practical.png)

### Screenshot 26 – Saving object permission settings
The object permission configuration is saved.
![Screenshot 26: Saving object permission settings](screenshots/26-aws-s3-practical.png)

### Screenshot 27 – Checking the successful object permission update
The console displays the result of the object permission operation.
![Screenshot 27: Checking the successful object permission update](screenshots/27-aws-s3-practical.png)

### Screenshot 28 – Viewing object properties and Object URL
The object details page displays object information and its Object URL.
![Screenshot 28: Viewing object properties and Object URL](screenshots/28-aws-s3-practical.png)

### Screenshot 29 – Reviewing the bucket list for cleanup
The bucket list is shown as part of the empty-and-delete cleanup activity.
![Screenshot 29: Reviewing the bucket list for cleanup](screenshots/29-aws-s3-practical.png)

## 14. Source files
The original workshop files are included for reference:
- `reference-material/Day3_AWS_S3.pptx` – original Day 3 presentation (8 slides).
- `reference-material/DevSecOps-Internship-Report-Day3.docx` – original Day 3 report containing the written notes and practical screenshots.
- `reference-material/devops-workshop-logo.png` – logo image included at the end of the report; it is retained separately and is not counted as one of the 29 practical screenshots.

## Conclusion
Day 3 introduced Amazon S3, its buckets and objects, namespace options, WORM and ACL terminology, and the security features used to protect stored data. The practical work covered creating a bucket, reviewing its settings, uploading a file, checking access and permissions, viewing object details and cleaning up the test bucket. The 29 report screenshots and the original PPTX and DOCX are included so that the documentation and evidence remain together in this repository.

---
**Documentation prepared from the Day 3 presentation and the Day 3 internship report.**