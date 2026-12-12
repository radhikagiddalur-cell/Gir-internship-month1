# Day 3 – AWS S3 Bucket (Buckets and Objects)

**Name:** Giddalur Radhika  
**Student ID:** STU-00059  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Date:** 3 December 2026  
**Topic:** Amazon Simple Storage Service (S3)

## 1. Introduction

Amazon Simple Storage Service (Amazon S3) is an object storage service provided by AWS. It stores data as objects inside buckets. Objects can be accessed and managed through the AWS Management Console, AWS CLI, SDKs and APIs.

S3 is designed for high durability and is commonly used for backups, archives, website assets, media files, logs and data analytics. Unlike an EC2 disk, an S3 bucket is object storage; it is not a server on which we install an operating system.

## 2. Objective

- Understand Amazon S3, buckets and objects.
- Learn the bucket namespace options shown in the AWS Console.
- Create a general purpose S3 bucket.
- Configure ownership, public access blocking, versioning and encryption.
- Upload and inspect an object.
- Understand bucket and object permissions.
- Learn the safe cleanup process for S3 resources.

## 3. Important S3 Concepts

### 3.1 Bucket

A bucket is a container for storing objects. A general purpose bucket is created in a selected AWS Region. Its name must follow S3 naming rules. For the global namespace, the name must be unique across AWS accounts and Regions.

### 3.2 Object

An object is the data stored in S3. It consists of the file data, an object key (the name used to identify it) and metadata.

### 3.3 Common use cases

- Backup and archive storage
- Images, videos and other website assets
- Static website content
- Application logs and analytics data

## 4. Bucket Creation

The trainer demonstrated the namespace choices available while creating a general purpose bucket:

- **Global namespace:** bucket names are unique across the S3 global namespace.
- **Account regional namespace:** bucket names are scoped to an AWS account and Region, rather than being globally unique across all accounts.

Choose the namespace appropriate to the use case and follow the naming rules displayed by the AWS Console. The practical screenshots include the namespace selection screens.

## 5. Creating an S3 Bucket

1. Sign in to the AWS Management Console.
<img width="904" height="426" alt="image" src="https://github.com/user-attachments/assets/e4eaca27-40ad-4330-9c3f-4a4f3313a2a8" />

2. Search for **S3** and open the Amazon S3 service.
3. Select **Create bucket**.
## Using Account regional name-space
<img width="904" height="378" alt="image" src="https://github.com/user-attachments/assets/c9da1206-339b-45e2-9721-0b9bab8f7c40" />

4. Choose the bucket type and namespace used for the exercise.
5. Enter a bucket name that meets the naming rules and select the required AWS Region.
6. Review the ownership, public access, versioning and encryption settings.
7. Keep security protections enabled unless the exercise has an approved reason to change them.
8. Select **Create bucket**.

![Enter bucket name](screenshots/03-enter-bucket-name.png)

## 6. Bucket Security and Data Protection

### 6.1 Object Ownership and ACLs

Object Ownership controls how ownership of objects is handled and whether access control lists (ACLs) are used. **Bucket owner enforced** is generally recommended because it disables ACLs and centralises access management through policies. Enable ACLs only when a specific application or lab requirement needs them.

![Object ownership options](screenshots/05-object-ownership.png)

### 6.2 Block Public Access

S3 Block Public Access provides safeguards against accidentally exposing buckets and objects to the public. Keep all Block Public Access settings enabled for normal private storage. Do not disable these protections on a real bucket unless public access is explicitly required, approved and carefully reviewed.

![Block Public Access settings](screenshots/04-block-public-access.png)

### 6.3 Bucket Versioning

Versioning stores multiple versions of an object in the same bucket. It can help recover from accidental overwrites or deletions. Versioning can increase storage usage because older versions are retained.

![Bucket versioning setting](screenshots/05-versioning-settings.png)

### 6.4 Default Encryption

S3 automatically encrypts new objects at rest by default. The console provides server-side encryption options, including S3-managed keys (SSE-S3) and AWS KMS keys (SSE-KMS). Select the option that meets the organisation's security requirements.

![Default encryption settings](screenshots/06-encryption-settings.png)

## 7. Uploading a File to the Bucket

1. Open the bucket created for the exercise.
2. In the **Objects** tab, select **Upload**.
3. Choose **Add files** and select the required file from the computer.
4. Review the upload details.
5. Select **Upload** and wait for the result message.
6. Return to the Objects list and confirm that the object appears.

![Upload an object](screenshots/07-upload-object.png)

![Upload successful](screenshots/08-upload-success.png)

![Object listed in the bucket](screenshots/09-object-in-bucket.png)

## 8. Understanding Permissions

S3 access can be managed using AWS Identity and Access Management (IAM) policies, bucket policies and (when enabled) object ACLs. Apply least privilege: grant only the access required for the task.

The practical session inspected the bucket Permissions tab and object ACL settings. The screenshots below document those console screens. Changing ACLs or granting access to Everyone can expose data; do not make objects public for a routine test. Prefer IAM and bucket policies, and keep Block Public Access enabled unless an authorised public-access use case requires otherwise.

![Bucket permissions overview](screenshots/10-bucket-permissions.png)

![Object ACL settings](screenshots/11-object-acl-settings.png)

![Object permission update](screenshots/12-object-permission-saved.png)

## 9. Viewing Object Details and Object URL

Open an object to inspect its properties, metadata, encryption information and Object URL. An Object URL is an address for the object; it does not automatically make a private object publicly accessible. Access still depends on the bucket and object permissions or an authorised method such as a presigned URL.

![Object details and URL](screenshots/13-object-details-and-url.png)

## 10. Emptying and Deleting a Bucket (Cleanup)

A bucket must be empty before it can be deleted. For a versioned bucket, delete all object versions and delete markers as well.

1. Open the bucket and review its contents.
2. Delete the test objects created for the exercise (and all versions/delete markers if versioning is enabled).
3. Confirm that the bucket is empty.
4. Return to the bucket list, select the intended test bucket and choose **Delete**.
5. Carefully confirm the bucket name before completing the deletion.

Only delete resources created for the workshop and make sure they are no longer needed. The screenshot below shows the S3 bucket list used during the cleanup portion of the practical; it is not, by itself, proof that a bucket deletion was completed.

![S3 bucket list during cleanup](screenshots/14-bucket-list-cleanup.png)

## 11. Learning Outcomes

After this practical session, I learned:

- What Amazon S3 is and how object storage works.
- The difference between buckets and objects.
- The bucket namespace options available in the console.
- How to create an S3 bucket and upload a file.
- The purpose of Object Ownership, ACLs and Block Public Access.
- How versioning and default encryption help protect stored data.
- How to inspect object properties and understand an Object URL.
- Why permissions should follow the principle of least privilege.
- The basic process for emptying and deleting a test bucket.

## 12. Conclusion

This session provided hands-on experience with Amazon S3. I learned how to create a bucket, upload and inspect objects, and review the main security settings such as Block Public Access, Object Ownership, versioning and encryption. The practical also highlighted the importance of managing permissions carefully and cleaning up test resources after use.

---

**Note:** Screenshots in this document are taken from my Day 3 workshop practical report. Console labels and layouts may vary as AWS updates its interface.
