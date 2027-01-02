# Day 15 · AWS IAM (Identity and Access Management)

**Name: Giddalur Radhika  
Student ID: STU-00059  
Internship: DevSecOps  
Organization: GIR Technologies  
Date: 14 December 2026**  
**Focus:** Identity management and permission-based access to AWS resources

---

## 1. Introduction to AWS IAM

AWS IAM (Identity and Access Management) is an AWS security service used to manage access to AWS resources.

IAM controls:

- **Authentication:** Verifying the identity of a user.
- **Authorization:** Determining which AWS services and actions a user is allowed to access.

For example, an IAM user may be allowed to view S3 buckets but may not be allowed to launch EC2 instances.

### 1.1 Core IAM Components

**1. IAM Users**

An IAM user represents an identity that can access AWS using configured credentials.

Example: `test`

**2. IAM Groups**

An IAM group is a collection of IAM users. Permissions attached to a group can be shared by its members.

Example: Developers, Testers, and Administrators.

**3. IAM Policies**

IAM policies are JSON documents that define permissions.

They specify which actions are allowed or denied on which AWS resources.

**4. IAM Roles**

An IAM role is an identity with permissions that can be assumed by an authorized user, application, or AWS service.

Roles provide temporary security credentials through AWS Security Token Service (STS).

### 1.2 Authentication vs Authorization

| Authentication | Authorization |
|---|---|
| Verifies user identity | Checks user permissions |
| Confirms who you are | Determines what you can do |
| Example: Username and password | Example: S3 read or EC2 access |

### 1.3 Permanent Access vs Temporary Access

| IAM User Policy | IAM Role |
|---|---|
| Permissions can remain attached to the user | Permissions are obtained by assuming the role |
| User credentials may remain valid until changed or revoked | STS credentials expire after the configured session duration |
| Long-term credentials require careful protection | Temporary credentials reduce long-term credential exposure |

**Important:** IAM roles are not automatically safer in every situation. Their security depends on correctly configured trust policies, permissions, and session duration.

---

## 2. Practical Implementation – AWS IAM

### Screenshot 1 – Introduction to IAM Fundamentals

The practical began with an introduction to AWS Identity and Access Management.

The main IAM components discussed were:

- Users
- User Groups
- Policies
- Roles

The difference between authentication and authorization was also explained.

AWS provides two common access methods:

1. AWS Management Console – graphical interface for managing AWS services.
2. AWS CLI – command-line interface for interacting with AWS services.

**Learning:** IAM helps administrators control access to AWS resources and implement security through permissions.

<img width="1470" height="956" alt="Screenshot 2026-12-21 at 6 51 48 PM" src="https://github.com/user-attachments/assets/fd8d6676-8e80-46da-9ed5-67965b295627" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 3 30 13 PM" src="https://github.com/user-attachments/assets/da943d3c-5431-40db-a356-4535b1f6ca03" />
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/54d8de40-eb94-4a16-9fb9-fe748bfd2fe4" />

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/8d6d7dbc-5215-46ab-93c4-a8dbe7250ac5" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 01 26 PM" src="https://github.com/user-attachments/assets/f132490c-20b9-497f-bb74-1443757cb858" />
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/010d7cab-1dc3-4ab9-a913-9a71c002566d" />
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/fba60d4d-46bc-43d6-b7b3-84a580d167ca" />
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/e1b4251c-8b6f-48e9-9555-526354e7310e" />

---

### Screenshot 2 – Permanent Access vs Temporary Access Using STS

The difference between directly attaching permissions to a user and using an IAM role was explained.

**Direct IAM user permissions:**

- Policies can be attached directly to an IAM user.
- The user receives the permissions defined in those policies.
- Long-term credentials must be protected carefully.

**IAM role with STS:**

- A user is authorized to assume a role.
- AWS STS provides temporary credentials.
- The credentials expire automatically after the session duration.

**Learning:** IAM roles are useful when temporary access is required instead of distributing long-term access keys.

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/c358407d-2872-43f9-8b1d-d4923dfbc170" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 03 34 PM" src="https://github.com/user-attachments/assets/d7e04620-80fd-480c-a056-d2c4f2aa7717" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 05 56 PM" src="https://github.com/user-attachments/assets/29fc9f28-4899-472b-9f1a-b10cc0fe614d" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 06 46 PM" src="https://github.com/user-attachments/assets/7635f8d3-f9f2-49f4-b3ce-583619c18aeb" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 06 52 PM" src="https://github.com/user-attachments/assets/bab45bdd-590e-4f9a-8ffa-02f7293a0c62" />
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/a25fe6d7-5762-4e9b-a5e6-bb6cc9fcf793" />

---

### Screenshot 3 – Create an IAM User

**Steps:**

1. Sign in to the AWS Management Console using an authorized administrator account.
2. Search for **IAM** in the AWS search bar.
3. Open the IAM service.
4. Select **Users** from the left navigation panel.
5. Click **Create user**.
6. Enter the username `test`.
7. Select the option to provide AWS Management Console access if required by the practical.
8. Choose the password configuration.
9. Enable the option requiring the user to create a new password at the next sign-in.
10. Continue to the permissions step.

**Explanation:**

An IAM user named `test-user` is created to demonstrate how AWS access works when no additional permissions have been assigned.

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/52cdc1e2-ef7b-475d-93f9-4444771cc9dd" />


<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/db6c7b74-83d9-4d63-a612-dffe518bc8a9" />

<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 08 23 PM" src="https://github.com/user-attachments/assets/665f8d98-73ce-4e33-b41d-8a66188be713" />

<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 08 30 PM" src="https://github.com/user-attachments/assets/9e692cc5-6949-4a75-85ad-d14dba0f2c1b" />

<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 08 44 PM" src="https://github.com/user-attachments/assets/19a043be-708b-47b4-9499-b19609d50492" />

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/38f0cc09-c2e1-4ec6-b427-6a1a1e91c08f" />

---

### Screenshot 4 – Review IAM User Permissions

On the **Set permissions** page, AWS provides different methods for assigning permissions.

The available options include:

- Add user to a group.
- Copy permissions from an existing user.
- Attach policies directly.

For this practical, the direct policy attachment page was inspected.

**Steps:**

1. Open the permissions configuration page.
2. Select the relevant permission method.
3. Review the available AWS managed policies.
4. Avoid attaching administrator-level permissions to the test user.
5. Continue with the configuration.

**Explanation:**

The purpose is to understand that a newly created IAM user should receive only the permissions required for its work.
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/187e3dda-05f1-480e-8061-d8c3376c91c1" />

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/479ebc63-f11b-445e-ba41-7a5faeb3b82f" />
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/72717213-0898-4000-81c1-e7001a9cb42b" />
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/dbe7112b-f48f-4350-9f1a-127ecb1d132e" />

---

### Screenshot 5 – IAM User Created Successfully

After reviewing the configuration, complete the user creation process.

AWS displays a confirmation page containing the newly created IAM user information.

**Steps:**

1. Review the username.
2. Confirm the selected console access settings.
3. Complete user creation.
4. Review the sign-in information provided by AWS.
5. Store any required credentials securely.

**Security Note:** Never publish passwords, AWS account credentials, or access keys in a public GitHub repository.

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/142601db-c78e-40d5-bb07-47e1bb9e520c" />
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/345b27b9-61d9-4411-932b-93da66940a64" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 20 12 PM" src="https://github.com/user-attachments/assets/8b711153-9d84-411e-9507-044ff3187205" />

---

### Screenshot 6 – Sign In as the IAM User

The newly created IAM user can be used to test the configured permissions.

**Steps:**

1. Open the AWS IAM sign-in URL provided for the account.
2. Enter the AWS account ID or account alias.
3. Enter the IAM username `test`.
4. Enter the configured password.
5. Complete the sign-in process.

**Explanation:**

This step demonstrates that IAM users can sign in independently using their own credentials.

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/051c793c-a102-41b4-8048-ec521ff61da8" />

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/affd0ec4-aa90-49bc-8f5d-8dfc9ab84253" />

<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 26 41 PM" src="https://github.com/user-attachments/assets/a6382ae4-0083-41fc-b038-0674cac318a5" />


<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/5b3a0ef6-fcb3-4845-8401-674942fb57a4" />
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/aea2ea6b-2fdf-43f8-994e-5da89871d0a6" />
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/5f0620b6-ff2a-4e99-8c01-d04c19314a20" />

---

### Screenshot 7 – Reset Password During First Sign-In

Because the password reset option was enabled during user creation, AWS prompts the user to create a new password.

**Steps:**

1. Open the password reset page.
2. Enter a new password.
3. Confirm the password.
4. Submit the password change.
5. Continue to the AWS Management Console.

**Explanation:**

Requiring a password change during the first sign-in helps ensure that the user establishes their own password.

---

### Screenshot 8 – Verify Default Access Denied

After signing in as `test`, inspect the AWS Management Console.

If no additional permissions have been assigned, the user may see access-denied messages when opening services or account-related information.

**Steps:**

1. Open the AWS Console Home page.
2. Review the available service panels.
3. Observe any access-denied messages.
4. Understand that successful sign-in does not mean the user has permission to access every AWS service.

**Explanation:**

Authentication confirms the identity of the user. Authorization determines what the user can access.

---

### Screenshot 9 – Verify EC2 Access Denied

The IAM user `test` is used to check access to the EC2 service.

**Steps:**

1. Open the AWS Console.
2. Search for **EC2**.
3. Select the EC2 service.
4. Open the Instances section.
5. Observe the access-denied message if the user does not have the required permission.

For example, AWS may deny the action:

`ec2:DescribeInstances`

**Explanation:**

The user does not have permission to describe EC2 instances. This demonstrates how IAM restricts access to AWS resources.

---

## 3. Create an IAM Role

### Screenshot 10 – Select Trusted Entity

An IAM role is created to provide controlled access to Amazon S3.

**Steps:**

1. Return to the authorized administrator session.
2. Open the IAM service.
3. Select **Roles** from the navigation panel.
4. Click **Create role**.
5. Under Trusted entity type, select **AWS account**.
6. Select **This account** for a same-account role.
7. Continue to the permissions step.

**Explanation:**

A trusted entity identifies who is allowed to assume the role.

In this practical, the role is configured for an authorized IAM identity within the same AWS account.

---

### Screenshot 11 – Attach Amazon S3 Permissions

On the Add permissions page, select the policy required for the practical.

**Steps:**

1. Search for `AmazonS3FullAccess`.
2. Review the policy name and description.
3. Select the policy if full S3 access is explicitly required for the lab.
4. Continue to the next step.

**Explanation:**

The selected policy grants broad S3 permissions to the role.

**Security Note:** `AmazonS3FullAccess` is a broad permission. In real projects, prefer a custom policy limited to the required bucket and actions.

---

### Screenshot 12 – Name the IAM Role and Review Trust Policy

Enter the role name:

`assume-role-s3-full`

**Steps:**

1. Enter the role name.
2. Review the trusted entity details.
3. Check the permissions policy.
4. Review the trust policy JSON.
5. Confirm that the trusted account and role configuration are correct.
6. Create the role.

A trust policy controls who can assume the role. It is different from the permissions policy, which defines what the role can do after it is assumed.

Example trust policy structure for a same-account IAM user:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::YOUR_ACCOUNT_ID:user/test"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

Replace `YOUR_ACCOUNT_ID` with your own AWS account ID.

---

### Screenshot 13 – Confirm IAM Role Creation

After creating the role, AWS displays the role in the IAM Roles list.

**Steps:**

1. Open IAM.
2. Select Roles.
3. Search for `assume-role-s3-full`.
4. Open the role.
5. Review the permissions attached to it.
6. Review the trust relationship.

**Explanation:**

The role is now available and can be assumed by an identity authorized by its trust policy and corresponding permissions.

---

### Screenshot 14 – Open Switch Role Option

Return to the IAM user `test` session.

**Steps:**

1. Sign in as the IAM user.
2. Open the account menu in the upper-right corner.
3. Locate the **Switch role** option.
4. Select it to open the role-switching form.

**Explanation:**

Switch Role allows an authorized user to assume another IAM role without signing in using a separate long-term user account.

---

## 4. Allow the IAM User to Assume the Role

### Screenshot 15 – Create an Inline Policy for AssumeRole

The IAM user needs permission to call the STS `AssumeRole` action.

**Steps:**

1. Return to the administrator session.
2. Open IAM.
3. Select Users.
4. Select the user `test`.
5. Open the Permissions tab.
6. Select **Add permissions** or **Create inline policy**, depending on the console interface.
7. Open the JSON policy editor.
8. Add a policy that allows the user to assume the intended role.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::YOUR_ACCOUNT_ID:role/assume-role-s3-full"
    }
  ]
}
```

**Explanation:**

This identity-based policy allows the user to request the specified role through AWS STS.

The role trust policy must also trust the user. Both sides must allow the assumption.

---

### Screenshot 16 – Specify the Target Role ARN

The Resource field identifies the role that the user is allowed to assume.

**Steps:**

1. Open the JSON policy editor.
2. Locate the `Resource` field.
3. Enter the ARN of the role created earlier.
4. Verify the account ID.
5. Verify the role name.
6. Review the policy before saving.

Example ARN format:

```text
arn:aws:iam::YOUR_ACCOUNT_ID:role/assume-role-s3-full
```

**Explanation:**

Specifying the exact role ARN limits the permission to the intended role rather than allowing the user to assume every role.

---

### Screenshot 17 – Name and Review the Inline Policy

After defining the policy, provide a meaningful policy name.

Example:

`allow-assume-s3-role`

**Steps:**

1. Review the policy JSON.
2. Confirm the `sts:AssumeRole` action.
3. Confirm the correct role ARN.
4. Enter the policy name.
5. Review the permission summary.
6. Create the policy.

---

### Screenshot 18 – Verify the Policy Attachment

After creating the inline policy, return to the IAM user permissions page.

**Steps:**

1. Open IAM Users.
2. Select `test`.
3. Open the Permissions tab.
4. Locate the newly created inline policy.
5. Confirm that it is attached to the correct IAM user.

**Explanation:**

The IAM user now has permission to request the specific role, subject to the role's trust policy.

---

## 5. Switch Role and Test S3 Permissions
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/517d3806-266a-4eb5-89fb-f074b5766ea9" />
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/e46a63d3-6c45-4315-9e87-ccd98b0774b9" />
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/39cf2800-b33d-46ac-bee6-73007eb8431a" />
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/1c7c17fa-8fc1-4299-be49-660faea64768" />
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/456d8690-4095-458c-8b57-99065cf07c45" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 33 03 PM" src="https://github.com/user-attachments/assets/02aaea1f-1d06-451c-b865-ef56dbcf5637" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 33 18 PM" src="https://github.com/user-attachments/assets/e54ca5f5-cbc8-4c5c-9cb9-1ad3248dae9d" />

### Screenshot 19 – Enter Switch Role Details

Return to the IAM user session and open the Switch Role form.

**Steps:**

1. Enter the AWS account ID.
2. Enter the role name `assume-role-s3-full`.
3. Add a display name if required.
4. Review the details.
5. Click **Switch Role**.

**Explanation:**

AWS checks whether the user is authorized to assume the role and whether the role trust policy permits the request.
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 35 05 PM" src="https://github.com/user-attachments/assets/15aa94bb-fff6-42ac-9e19-cf2e1a41bca1" />

---

### Screenshot 20 – Successfully Switch into the IAM Role

After a successful role switch, the AWS Console indicates that the session is operating under the assumed role.

**Steps:**

1. Observe the account menu.
2. Verify the displayed role or session name.
3. Confirm that the console is no longer operating only as the original IAM user.
4. Continue testing the role permissions.

**Explanation:**

The assumed role provides temporary credentials for the session. The actual permissions available are determined by the role's attached policies and any applicable restrictions.
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 35 45 PM" src="https://github.com/user-attachments/assets/a09096b9-d560-4393-80e3-642b84a9ee51" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 35 54 PM" src="https://github.com/user-attachments/assets/a290f328-8218-4f97-bc45-79aec325443b" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 37 13 PM" src="https://github.com/user-attachments/assets/220e5318-984b-4ef7-bdd0-5fca31bb35ae" />
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/75d65b7b-5bf1-4601-9928-5fe30315fa31" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 38 13 PM" src="https://github.com/user-attachments/assets/6b1fadab-7b09-4b57-8acc-121eaaec6a53" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 38 28 PM" src="https://github.com/user-attachments/assets/fedee585-76d0-438b-9956-d342814d4458" />

---

### Screenshot 21 – Open Amazon S3 and Create a Bucket

Now test the S3 permissions provided by the assumed role.

**Steps:**

1. While using the assumed role, search for **S3**.
2. Open Amazon S3.
3. Select **Create bucket**.
4. Enter a globally unique bucket name.
5. Select the required AWS Region.
6. Review the bucket settings.

Example bucket name:

`my-bucket-unique-name`

**Explanation:**

S3 bucket names must be globally unique across the AWS partition. Use a name that is not already taken.
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/7b4b0b82-8610-4e13-9155-68071dbd8d78" />


### Screenshot 22 – Configure S3 Bucket Settings

Review the bucket configuration before creating it.

**Steps:**

1. Check the selected AWS Region.
2. Keep **Block all public access** enabled unless a specific approved use case requires otherwise.
3. Review the bucket versioning setting.
4. Leave versioning disabled for this basic demonstration if it is not required.
5. Review the remaining settings.
6. Click **Create bucket**.

**Explanation:**

Blocking public access helps prevent accidental exposure of bucket contents. Versioning can be enabled when multiple versions of objects need to be preserved.
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 39 44 PM" src="https://github.com/user-attachments/assets/8181f834-4bc8-4f91-9cc4-75869f3ca912" />


### Screenshot 23 – Verify S3 Bucket Creation

After selecting Create bucket, AWS displays the bucket in the S3 bucket list.

**Steps:**

1. Return to the General purpose buckets page.
2. Locate the newly created bucket.
3. Verify its name.
4. Verify the selected Region.
5. Open the bucket to inspect its details.

**Explanation:**

Successful bucket creation confirms that the assumed role has the required S3 permissions for this operation.
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 40 31 PM" src="https://github.com/user-attachments/assets/3d5c351c-e9d5-40ac-965b-08d272b103f5" />

<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 40 37 PM" src="https://github.com/user-attachments/assets/9e7cb64e-35da-4520-9180-18bcf05177dd" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 41 13 PM" src="https://github.com/user-attachments/assets/689cdbbf-43ce-4de2-9b53-e3128ad9a39e" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 41 34 PM" src="https://github.com/user-attachments/assets/218106b4-4734-4974-81ab-770381352b2b" />


### Screenshot 24 – Verify Least Privilege Using EC2 Access Denied

Finally, verify that the assumed role does not automatically receive access to unrelated AWS services.

**Steps:**

1. Keep the assumed-role session active.
2. Search for EC2.
3. Open the EC2 service.
4. Select Instances.
5. Observe the access-denied message if the role has no EC2 permissions.

For example, the denied action may be:

`ec2:DescribeInstances`

**Explanation:**

The role has the S3 permissions configured for the practical, but it does not have permission to describe EC2 instances.

This demonstrates the principle of **Least Privilege**: an identity should receive only the permissions required to perform its intended tasks.

![Screenshot 24 – EC2 Access Denied and Least Privilege](Images/24.png)

---

## 6. Learning Outcomes

After completing this practical, I learned:

1. The purpose of AWS IAM and its role in cloud security.
2. The difference between authentication and authorization.
3. The functions of IAM users, groups, policies, and roles.
4. How to create an IAM user and review its permissions.
5. How to understand access-denied errors.
6. How to create an IAM role with an appropriate trusted entity.
7. How to attach an S3 permissions policy to a role.
8. How to configure the `sts:AssumeRole` permission.
9. How to switch from an IAM user session into an IAM role.
10. How to verify S3 access using the assumed role.
11. How to apply the principle of least privilege.

## 7. Conclusion

In this practical, I learned how to use AWS IAM to manage access to AWS resources.

I created an IAM user, examined the default access restrictions, created an IAM role, and configured the permissions required to assume that role through AWS STS.

After switching into the role, I tested Amazon S3 access by creating a bucket. I also checked EC2 access to understand how permissions can be restricted to specific services.

This practical improved my understanding of AWS identity management, temporary role-based access, IAM policies, and the principle of least privilege.

**End of Day 15 – AWS IAM Practical Report**
## Overview
In this session, the trainer explained AWS IAM concepts and demonstrated their practical implementation. IAM helps control **who can access AWS resources and which actions they can perform**.

## By the end of this class, I learnt:
- Create IAM users and groups.
- Understand IAM roles and policies.
- Apply the principle of least privilege.

## Topics covered
IAM users · Groups · Roles · Policies · Least privilege

---

## 1. Understanding the IAM access model

IAM identities make requests to AWS. AWS evaluates applicable permissions before allowing or denying access.

![IAM access model](images/01_iam_access_model.png)

**Explanation**
1. An IAM user or assumed role makes a request.
2. AWS evaluates the policies that apply to the identity and request.
3. The request is allowed only when the applicable authorization rules permit it. An explicit deny overrides an allow.

## 2. IAM users and groups

An **IAM user** represents an identity that can be assigned credentials and permissions. An **IAM group** is a collection of IAM users. Policies attached to a group help manage common permissions for its members.

![IAM users and groups](images/02_users_groups.png)

**Practical workflow (AWS Console)**
1. Sign in to an AWS training account you are authorized to use.
2. Search for **IAM** and open the IAM service.
3. Open **Users** and choose **Create user**.
4. Enter a practice username and follow the console prompts.
5. Create or select a suitable group if group-based access is part of the lab.
6. Add the practice user to the group.
7. Review the permissions and verify the user's group membership.

**Remember:** Give each person an individual identity. Avoid sharing one IAM user's credentials.

## 3. IAM roles

An **IAM role** is an identity with permissions that can be assumed temporarily by a trusted principal, such as an AWS service or authorized user. Roles are commonly used to let an EC2 instance access another AWS service without storing long-term access keys on the instance.

![IAM roles](images/03_roles.png)

**Practical workflow (AWS Console)**
1. In IAM, open **Roles** and choose **Create role**.
2. Select the trusted entity type used in the trainer's exercise.
3. Select the intended service or use case.
4. Attach only the policy required for the exercise.
5. Enter a clear role name and review the trust and permission details.
6. Create the role.
7. If the lab uses EC2, attach the role to the intended instance by following the trainer's steps.
8. Verify that the service can perform only the permitted task.

## 4. IAM policies

An **IAM policy** is a document that defines permissions. A policy statement commonly includes:
- **Effect:** `Allow` or `Deny`.
- **Action:** The operation being requested.
- **Resource:** The AWS resource the statement applies to.
- **Condition (optional):** Additional requirements for the permission.

![IAM policy structure](images/04_policy_structure.png)

**Illustrative policy — read-only access to one named S3 bucket**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:ListBucket"],
      "Resource": "arn:aws:s3:::example-training-bucket"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject"],
      "Resource": "arn:aws:s3:::example-training-bucket/*"
    }
  ]
}
```

Replace `example-training-bucket` with a bucket created for your own lab. This example allows listing and reading objects in that bucket; it does not grant upload or delete access.

**Practical workflow (AWS Console)**
1. Open **IAM → Policies**.
2. Choose **Create policy**.
3. Use the visual editor or JSON editor as demonstrated by the trainer.
4. Specify the required service, actions and resource scope.
5. Review the policy carefully.
6. Give the policy a meaningful name and create it.
7. Attach it to the intended user, group or role.
8. Recheck the permissions summary.

## 5. Principle of least privilege

Least privilege means granting only the permissions needed to complete a task, and no more.

![Least privilege workflow](images/05_least_privilege.png)

**How to apply it**
1. Identify the exact task the identity must perform.
2. List only the actions needed for that task.
3. Limit the policy to the required resource or resources.
4. Avoid broad permissions such as `Action: "*"` and `Resource: "*"`, unless there is a clearly justified administrative requirement.
5. Test access with the intended identity.
6. Review permissions regularly and remove access that is no longer needed.


## 6. Practical Implementation :-

<img width="1470" height="956" alt="Screenshot 2026-12-21 at 6 51 48 PM" src="https://github.com/user-attachments/assets/f75ca69e-005e-47de-8724-8b5c061a2d97" />

<img width="1470" height="956" alt="Screenshot 2026-12-21 at 6 53 54 PM" src="https://github.com/user-attachments/assets/479f1921-04cd-4114-b88e-ef9710874a60" />

<img width="2714" height="1404" alt="image" src="https://github.com/user-attachments/assets/b47c318b-02cb-45f8-bb07-eefe804ce2dd" />

<img width="2703" height="1371" alt="image" src="https://github.com/user-attachments/assets/12b552ac-2a21-4d4d-9620-9ee048cc36cd" />

<img width="1470" height="956" alt="Screenshot 2026-12-21 at 7 00 33 PM" src="https://github.com/user-attachments/assets/ce8c4bc3-63d6-4c6e-bb49-394257b93dd6" />

<img width="2746" height="1307" alt="image" src="https://github.com/user-attachments/assets/5f56b668-2323-40e2-89e8-49c12e85d170" />

<img width="2719" height="1026" alt="image" src="https://github.com/user-attachments/assets/b0fc24f4-5dd7-4491-9beb-610dd82d8e2d" />

<img width="2738" height="1439" alt="image" src="https://github.com/user-attachments/assets/8b836f7a-af3c-4ee5-a351-2b1a1c558b32" />

<img width="1470" height="956" alt="Screenshot 2026-12-20 at 12 00 04 PM" src="https://github.com/user-attachments/assets/f14e3f15-e61c-407e-bf08-0c158e68e5a2" />

<img width="1470" height="956" alt="Screenshot 2026-12-20 at 12 00 32 PM" src="https://github.com/user-attachments/assets/7f9bde88-be14-4253-9299-317af8af36b0" />

<img width="1470" height="956" alt="Screenshot 2026-12-20 at 12 03 59 PM" src="https://github.com/user-attachments/assets/465d21dc-2a77-4932-964a-4ab2f1aaee1d" />

<img width="1470" height="956" alt="Screenshot 2026-12-20 at 12 05 20 PM" src="https://github.com/user-attachments/assets/6354aef1-0213-48ab-a99c-847ba8982279" />

<img width="1470" height="956" alt="Screenshot 2026-12-20 at 12 08 25 PM" src="https://github.com/user-attachments/assets/7ee69b67-db02-4724-9aea-c67e361cb946" />

<img width="1470" height="956" alt="Screenshot 2026-12-20 at 12 09 16 PM" src="https://github.com/user-attachments/assets/6209039c-439c-4053-9aa4-afe56d5732f7" />

<img width="1470" height="956" alt="Screenshot 2026-12-20 at 12 09 31 PM" src="https://github.com/user-attachments/assets/f965228c-667a-4e01-ad3a-d000242e893a" />

<img width="1470" height="956" alt="Screenshot 2026-12-20 at 12 20 58 PM" src="https://github.com/user-attachments/assets/7e7f073d-0d2c-47c2-a982-b812597ebac4" />

<img width="1470" height="956" alt="Screenshot 2026-12-20 at 12 22 16 PM" src="https://github.com/user-attachments/assets/a9e10890-406f-4516-96cd-351289c28c21" />

<img width="1470" height="956" alt="Screenshot 2026-12-20 at 12 26 28 PM" src="https://github.com/user-attachments/assets/fe359019-d640-4c3c-ab5e-aab80b919e76" />

<img width="1470" height="956" alt="Screenshot 2026-12-18 at 7 00 44 AM" src="https://github.com/user-attachments/assets/9d3eebb8-450f-4eca-99ac-137e7425a8b8" />


<img width="2623" height="1440" alt="image" src="https://github.com/user-attachments/assets/f66e62fd-477a-4c5e-8f6c-687cb6127145" />



<img width="1470" height="956" alt="Screenshot 2026-12-20 at 12 27 45 PM" src="https://github.com/user-attachments/assets/f4e8af4d-cb9a-4f6a-ba9b-8bc3a87092f0" />

<img width="1470" height="956" alt="Screenshot 2026-12-20 at 12 28 00 PM" src="https://github.com/user-attachments/assets/d3a474e6-3cfe-4230-92b9-2f6eac3b11a7" />







## 7. Practical session summary

| Order | Practical activity | What to verify |
|---|---|---|
| 1 | Create a practice IAM user | User appears in the IAM Users list |
| 2 | Create a group and add the user | User membership is visible |
| 3 | Create or review an IAM policy | Actions and resources are correctly scoped |
| 4 | Attach a policy to the intended identity | Permissions summary is correct |
| 5 | Create and review an IAM role | Trusted entity and permissions are correct |
| 6 | Test access and review permissions | Required action works; unrelated access is not granted |

> **Lab safety:** Use only an AWS account you are authorized to use. Never commit passwords, access keys, secret keys or personal access tokens. Remove or blur account IDs, email addresses and personal details from screenshots before uploading them.

## 8. Key takeaways
- IAM controls access to AWS resources.
- Users represent identities; groups organize users with common permissions.
- Roles provide temporary permissions to trusted principals.
- Policies define allowed and denied actions on resources.
- Least privilege reduces unnecessary access and improves security.

## 9. Useful AWS documentation
- [What is IAM? — AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
- [IAM users](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users.html)
- [IAM user groups](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_groups.html)
- [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)
- [IAM policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html)
- [Security best practices in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)

---

