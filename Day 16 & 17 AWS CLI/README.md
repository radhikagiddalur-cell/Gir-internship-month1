# Day 16 & 17 - AWS IAM Assume Role 

**Name: Giddalur Radhika  
Student ID: STU-00059  
Internship: DevSecOps  
Organization: GIR Technologies  
Date: 14 December 2026**  
## Topics:-**IAM roles · Trust policies · Permission policies · AWS STS · sts:AssumeRole · Temporary credentials**


## Overview
Learn how an IAM user in an AWS account can assume an IAM role in the same account and receive temporary credentials through AWS Security Token Service (AWS STS). The practical covers role creation, trust policies, user permissions, `sts:AssumeRole`, and verification of the assumed-role identity.

## Learning outcomes
- Configure an IAM role and its trust policy.
- Grant an IAM user permission to assume the role.
- Obtain temporary credentials using AWS STS.
- Verify the assumed role identity.

## Introduction

AWS provides two ways to interact with its services:

- **GUI (Graphical User Interface):** Allows users to interact with a computer using graphical elements such as icons, buttons, menus, and windows.
- **CLI (Command Line Interface):** Allows users to interact with a computer by typing text-based commands into a terminal or command prompt.


## 1. Core concepts

### IAM Role
An IAM role is an identity with permissions that can be assumed by a trusted user, service, or other principal. It provides temporary access without sharing long-term credentials.

### Trust policy
The trust policy is attached to the role. It specifies which principal can assume the role and under what conditions.

### Permission policy
The calling IAM user needs an identity-based permission allowing `sts:AssumeRole` on the target role ARN. The role itself also needs a permissions policy defining what its assumed-role session can do.

### AWS STS and temporary credentials
AWS Security Token Service issues temporary credentials for an assumed role. These credentials include an access key ID, secret access key, and session token, and expire after the session duration. Protect them like passwords.

## 2. Same-account AssumeRole flow

```text
IAM User
   |  User policy allows sts:AssumeRole on target role
   v
AWS STS  <---- Role trust policy trusts the IAM user
   |
   | Returns temporary credentials
   v
Assumed Role Session
   |
   | Uses permissions attached to the role
   v
Allowed AWS resources
```

For same-account role assumption, the user must be allowed to call `sts:AssumeRole`, and the role's trust policy must trust that user. The role's permission policies determine what the resulting session can do. An applicable explicit Deny can still block access.

## 3. Practical implementation using AWS Console

## 1. Installing AWS CLI

1. If you are using Mac, select Mac OS on the AWS CLI download page.
2. Select the **MSI installer** and download it.
3. Open the downloaded file and complete the installation.

<img width="1470" height="956" alt="Screenshot 2026-12-26 at 10 40 50 AM" src="https://github.com/user-attachments/assets/cd490205-67d4-4ca7-99cb-2299097835e9" />
<img width="1470" height="956" alt="Screenshot 2026-12-26 at 10 41 02 AM" src="https://github.com/user-attachments/assets/d6af85d7-ea29-4ef2-a888-c7c62dc9ac35" />
<img width="1470" height="956" alt="Screenshot 2026-12-26 at 10 42 06 AM" src="https://github.com/user-attachments/assets/0b283ffc-252c-4e73-851c-f984a9680384" />

## 2. Creating an IAM User Group

1. Search for **IAM** in the AWS Console and open it.
2. Select **User groups** and choose **Create group**.
3. Enter a group name.
4. Attach the **AmazonS3FullAccess** permission policy and create the group.
5. Confirm that the user group has been created.





<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 29 59 PM" src="https://github.com/user-attachments/assets/2982a1e1-6a16-4c8a-869f-b1d54ec43910" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 30 29 PM" src="https://github.com/user-attachments/assets/37b5d058-e351-4de1-b79d-005e319e66b7" />





<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 32 05 PM" src="https://github.com/user-attachments/assets/437c00c8-e21e-4127-9d5e-ec21448000e0" />

## 3. Creating an IAM User

1. Start creating a new IAM user.
2. Enter the user name and configure console credentials.
3. Add the user to the group created above.
4. Review the details and create the user.
5. Save the console sign-in details securely and download the CSV file if offered.
6. Open a new tab and sign in using the new user's credentials.
7. Change the temporary password.
8. Confirm that the user account is ready.



<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 32 33 PM" src="https://github.com/user-attachments/assets/03001c62-1ef6-4ffe-8e4d-c875cc586e82" />



<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 32 48 PM" src="https://github.com/user-attachments/assets/8957b8db-72d9-42d2-ae9a-47fb947fea16" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 33 03 PM" src="https://github.com/user-attachments/assets/40b73b89-52dd-4709-b67f-7e2e0fbe2cd8" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 33 18 PM" src="https://github.com/user-attachments/assets/512b4e0f-badd-498e-bece-1bb9fc3fc1ed" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 35 05 PM" src="https://github.com/user-attachments/assets/163a50b5-7d59-4df9-93cd-b7e20a8f9b96" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 35 45 PM" src="https://github.com/user-attachments/assets/fad294b0-59c5-4341-a164-918262e7bb94" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 35 54 PM" src="https://github.com/user-attachments/assets/fac9f9ac-26f6-46d7-acda-5fe7e28eea8e" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 37 13 PM" src="https://github.com/user-attachments/assets/5015a601-a098-41f6-ac9c-fed681693f56" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 37 20 PM" src="https://github.com/user-attachments/assets/68c0543b-440c-4687-bcc7-9e3502c19881" />




<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 38 28 PM" src="https://github.com/user-attachments/assets/e4f45e7a-2046-4966-ab62-9776d9211239" />

## 4. Creating an S3 Bucket Using the GUI

1. Sign in to the newly created user account.
2. Open Amazon S3 and choose **Create bucket**.
3. Enter a Account Regional Namespace bucket name and create the bucket.
4. Confirm that the bucket appears in the bucket list.





<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 38 40 PM" src="https://github.com/user-attachments/assets/9153ebaa-c0fa-410c-a392-af10d762a3cb" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 39 44 PM" src="https://github.com/user-attachments/assets/bbf1c1be-ac33-4026-995e-5266553e3f60" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 40 31 PM" src="https://github.com/user-attachments/assets/a90f71af-1acb-4710-a06d-f08dd8910e1c" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 40 37 PM" src="https://github.com/user-attachments/assets/0c52bd24-8c64-4d0f-a1ec-7ffba918ff4b" />



<img width="1470" height="956" alt="Screenshot 2026-12-22 at 4 41 34 PM" src="https://github.com/user-attachments/assets/7e249d4c-ed31-45e4-acb2-ecfbdf8b2323" />

## 5. Creating an Access Key

1. Open the IAM user and go to **Security credentials**.
2. Select **Create access key**.
3. Choose the **CLI** use case.
4. Continue and create the access key.
5. Copy the access key and secret access key and store them securely.




<img width="1470" height="956" alt="Screenshot 2026-12-22 at 6 37 41 PM" src="https://github.com/user-attachments/assets/e6c2f84c-6353-4e50-b4d4-971c5ae9bf7b" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 6 37 59 PM" src="https://github.com/user-attachments/assets/e3b74c51-9d61-4fe9-804f-868cc9913fd2" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 6 38 14 PM" src="https://github.com/user-attachments/assets/70e8876a-46f6-4d27-9b81-37ef539699d1" />


## 6. Configure AWS CLI

Open Git Bash or a terminal and run:

```bash
aws configure
```

Enter the following when prompted:

- AWS Access Key ID
- AWS Secret Access Key
- Default region name
- Default output format: `json`

<img width="1047" height="348" alt="Screenshot 2026-12-22 at 6 52 38 PM" src="https://github.com/user-attachments/assets/aed0a451-4937-41cd-9547-a73e2c0c7198" />

### Verify the configuration

```bash
aws sts get-caller-identity
```

This command displays the AWS account and identity associated with the configured credentials.

## Check buckets

<img width="1470" height="956" alt="Screenshot 2026-12-22 at 7 00 13 PM" src="https://github.com/user-attachments/assets/9696fe03-f005-4d53-b059-2e5cc5302b50" />

## 7. List S3 Buckets

```bash
aws s3 ls
```
This command lists the S3 buckets available to the configured AWS identity.



<img width="1470" height="956" alt="Screenshot 2026-12-22 at 7 41 20 PM" src="https://github.com/user-attachments/assets/7b7f5bf3-6aeb-46d4-9111-fc49839c7d77" />


## 8. Create an S3 Bucket Using CLI


```bash
aws s3api create-bucket --bucket s3-demo-bucket-21-12 --region us-east-1
```


```bash
aws s3api create-bucket \
  --bucket YOUR-UNIQUE-BUCKET-NAME \
  --region us-east-1 \
  --create-bucket-configuration LocationConstraint=us-east-1
```


## 9. View and Change Bucket Ownership Controls

View the current ownership controls:

```bash
aws s3api get-bucket-ownership-controls --bucket s3-demo-bucket-25-12
```

Set Object Writer ownership:

```bash
aws s3api put-bucket-ownership-controls \
  --bucket s3-demo-bucket-25-12 \
  --ownership-controls 'Rules=[{ObjectOwnership=ObjectWriter}]'
```

Verify the result in the AWS Console.

<img width="1470" height="956" alt="Screenshot 2026-12-22 at 7 09 48 PM" src="https://github.com/user-attachments/assets/a2700f24-4671-49dd-8ffe-b19ea75643c7" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 7 10 05 PM" src="https://github.com/user-attachments/assets/02fff0a4-9b6a-4569-88d7-6aff339937d5" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 7 14 18 PM" src="https://github.com/user-attachments/assets/a01f4540-ea5e-467e-a6e0-82813a3d1977" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 7 14 29 PM" src="https://github.com/user-attachments/assets/9062caa9-032a-4438-be75-7f6d4de873f4" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 7 14 29 PM" src="https://github.com/user-attachments/assets/76cd84ed-40ca-42c1-a4a4-36eab9ce61fe" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 7 14 54 PM" src="https://github.com/user-attachments/assets/be078c3c-8a2c-42f1-a082-3832f3307f77" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 7 20 01 PM" src="https://github.com/user-attachments/assets/fd93474a-5cd7-43e3-96cb-b36851e36916" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 7 33 14 PM" src="https://github.com/user-attachments/assets/7a1b6673-de3b-41b1-b60b-a7cb9fa0d236" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 7 33 45 PM" src="https://github.com/user-attachments/assets/4de5437d-404f-4d91-998d-ff423b053e5c" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 7 39 48 PM" src="https://github.com/user-attachments/assets/8992b0d5-f5e9-4468-9d5c-fca6b2744227" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 7 40 24 PM" src="https://github.com/user-attachments/assets/e5178115-eda7-4f02-88bf-f616d3d2e1cf" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 7 40 39 PM" src="https://github.com/user-attachments/assets/84f6f43a-b2b7-4175-8177-ac7dbbf422a0" />

<img width="1470" height="956" alt="Screenshot 2026-12-22 at 7 41 35 PM" src="https://github.com/user-attachments/assets/00bf216b-7662-490a-9468-37ec494add96" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 7 41 44 PM" src="https://github.com/user-attachments/assets/85421a52-e578-4e02-afbc-05ae0856a2e1" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 7 42 18 PM" src="https://github.com/user-attachments/assets/99f39845-317d-4eb0-8b6e-efe9e899a2fd" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 7 42 29 PM" src="https://github.com/user-attachments/assets/8103d00e-25f2-434f-a2d0-a2fa60e05a12" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 7 43 02 PM" src="https://github.com/user-attachments/assets/1c407e6e-a5d1-4ba0-addd-07aedb343ea6" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 7 47 29 PM" src="https://github.com/user-attachments/assets/453f9fc8-b0fc-4a77-a4d1-cc996d137987" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 7 47 38 PM" src="https://github.com/user-attachments/assets/ceb8ba8e-464d-49f1-948a-5b1971a7fbfc" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 7 53 38 PM" src="https://github.com/user-attachments/assets/199a0538-8ad2-496f-aadf-4a8c6cfa2cf3" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 7 53 46 PM" src="https://github.com/user-attachments/assets/50c1320c-fba9-429f-b88d-2519dcacaaae" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 7 53 51 PM" src="https://github.com/user-attachments/assets/8fc7df8f-0de4-43d8-b7eb-f42d8d5ebb94" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 7 54 32 PM" src="https://github.com/user-attachments/assets/228ac8bb-9f12-4383-8820-fa13dfa04242" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 7 54 48 PM" src="https://github.com/user-attachments/assets/ebfd482e-c820-41f6-a701-a288afc95c21" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 7 57 02 PM" src="https://github.com/user-attachments/assets/3597b33c-a5b1-4cd6-9f1e-b790bd64400b" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 7 58 08 PM" src="https://github.com/user-attachments/assets/1a798495-8705-4f35-9f44-6c7c7d0390c5" />
<img width="1470" height="956" alt="Screenshot 2026-12-22 at 7 58 27 PM" src="https://github.com/user-attachments/assets/8a65ca5c-0bc2-4092-9dd6-94c98c9c9322" />



















Use the approved training account. The names and account number below are examples; replace them with your trainer's lab values.

### Step 1 — Open IAM and identify the user
1. Sign in to the approved AWS training account.
2. Search for **IAM** and open the IAM dashboard.
3. Identify the IAM user that will assume the role.
4. Record the user ARN and account ID for your private lab notes.
5. Do not expose passwords, access keys, secret keys, or session tokens in screenshots.

### Step 2 — Create the IAM role
1. In IAM, open **Roles** and select **Create role**.
2. Select **AWS account** as the trusted entity type.
3. Select **This account** for same-account access.
4. If possible, specify the intended IAM user as the trusted principal. Otherwise, create the role and edit its trust policy in the next step to name the specific user.
5. Continue to permissions and attach only the permissions required by the exercise.
6. Enter a name such as `Day16-SameAccount-AssumeRole`.
7. Review and create the role.

### Step 3 — Configure the role trust policy
1. Open the new role.
2. Select **Trust relationships** and choose **Edit trust policy**.
3. Replace the sample account ID and username below with the actual values.
4. Save the policy.

Example trust policy trusting one IAM user:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:user/day16-trainee"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

Do not leave the placeholder account ID or username unchanged. Avoid wildcard principals for this exercise.

### Step 4 — Grant the IAM user permission to assume the role
1. Open **Users** and select the intended IAM user.
2. Open the **Permissions** tab.
3. Add an inline policy or attach a suitable policy as directed by the trainer.
4. Use the JSON editor and replace the account ID and role name with the real values.
5. Review and save.

Example identity-based policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::123456789012:role/Day16-SameAccount-AssumeRole"
    }
  ]
}
```

This grants permission to assume only the specified role. It does not directly grant the user the role's other permissions.

### Step 5 — Review the role permissions
1. Return to **IAM → Roles** and open the role.
2. Select **Permissions**.
3. Confirm that the role has only the permissions needed for the practical.
4. For a simple identity-verification exercise, additional service permissions may not be necessary.

### Step 6 — Review both policy sides
Confirm that:
- The role trust policy trusts the intended IAM user.
- The IAM user policy allows `sts:AssumeRole` on the exact role ARN.
- The role has only the required permissions.
- No applicable explicit Deny, permissions boundary, session policy, or organization restriction blocks the request.

## 4. Assume the role using AWS CLI

Configure AWS CLI using the approved training method. First verify the source identity:

```bash
aws sts get-caller-identity
```

Request an assumed-role session:

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::123456789012:role/Day16-SameAccount-AssumeRole \
  --role-session-name Day16PracticeSession
```

Replace the example account ID and role name. The response contains temporary credentials. Do not publish or commit the raw response, secret access key, or session token.

### Recommended profile configuration

You can configure the CLI to assume the role from an existing source profile. Add entries like these to `~/.aws/config`:

```ini
[profile day16-user]
region = ap-south-1

[profile day16-assumed-role]
role_arn = arn:aws:iam::123456789012:role/Day16-SameAccount-AssumeRole
source_profile = day16-user
role_session_name = Day16PracticeSession
region = ap-south-1
```

The `day16-user` source profile must already be securely configured. Do not put secret keys in `~/.aws/config`; use the protected credentials file or an approved credential provider.

Verify the assumed identity:

```bash
aws sts get-caller-identity --profile day16-assumed-role
```

The returned ARN should look similar to:

```text
arn:aws:sts::123456789012:assumed-role/Day16-SameAccount-AssumeRole/Day16PracticeSession
```

The account ID and role/session names should match the actual lab values.

## 5. Verify the practical
1. Run `aws sts get-caller-identity` with the assumed-role profile.
2. Confirm the account ID is the expected account.
3. Confirm the ARN contains `assumed-role` and the expected role name.
4. If instructed, test an approved AWS action permitted by the role.
5. Record the result without recording credentials.

## 6. Common errors and troubleshooting

| Error or symptom | What to check |
|---|---|
| `AccessDenied` for `sts:AssumeRole` | User policy allows `sts:AssumeRole` on the exact role ARN. |
| Trust relationship error | Role trust policy trusts the exact IAM user ARN. |
| Wrong role or account in ARN | Check role ARN and active AWS profile. |
| CLI uses another identity | Run `aws sts get-caller-identity` and inspect the selected profile. |
| Expired token | Start a new role session through the approved credential provider. |
| Assumed role cannot perform an action | Review role permission policies and any explicit Deny or boundary. |

## 7. Security best practices
- Trust only the users or services that need to assume the role.
- Grant `sts:AssumeRole` only on the required role ARN.
- Give the role only the permissions needed for its task.
- Prefer temporary credentials over sharing long-term access keys.
- Protect temporary credentials and never commit them to GitHub.
- Use meaningful role-session names for audit visibility.
- Review trust policies and permissions regularly.
- Never include passwords, access keys, secret keys, or session tokens in screenshots or reports.

## 8. What I learned
I learned how IAM roles provide temporary access and how trust policies identify who can assume a role. I understood that the calling IAM user needs permission for `sts:AssumeRole`, while the role trust policy must trust that user. I also learned how AWS STS returns temporary credentials and how `aws sts get-caller-identity` verifies an assumed-role session.

## 9. Practical screenshots
Upload your Day 16 practical screenshots manually into the `screenshots/` folder in the order demonstrated in class. Suggested filenames:

```text
01-open-iam-dashboard.png
02-identify-iam-user.png
03-open-iam-roles.png
04-create-role.png
05-select-same-account.png
06-review-role-permissions.png
07-create-role.png
08-open-trust-relationships.png
09-edit-trust-policy.png
10-save-trust-policy.png
11-open-user-permissions.png
12-add-assume-role-policy.png
13-review-user-policy.png
14-review-role-policy.png
15-open-terminal.png
16-check-source-identity.png
17-run-assume-role-command.png
18-review-sts-result-redacted.png
19-configure-role-profile.png
20-verify-assumed-role-identity.png
```

Continue numbering for the remaining screenshots from your practical. Redact all passwords, access keys, secret keys, session tokens, and other credentials before adding screenshots to the repository.

Add each image to this README using its exact filename and a relative path. Example:

```markdown
### Step 1 — Open the IAM dashboard
![IAM dashboard](screenshots/01-open-iam-dashboard.png)
```

Only use captions that accurately describe what each screenshot shows.

---

**Day:** 16  
**Category:** AWS Networking & Security  
**Topic:** AWS IAM Assume Role (Same Account)  
**Practical:** Role creation, trust policy, user permission, AWS STS AssumeRole, temporary credentials, and identity verification
