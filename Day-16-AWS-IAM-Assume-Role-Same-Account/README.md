# Day 16 · AWS IAM Assume Role (Same Account)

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
