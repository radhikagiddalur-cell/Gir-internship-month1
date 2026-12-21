# Day 15 · AWS IAM (Identity and Access Management)

**Name: Giddalur Radhika  
Student ID: STU-00059  
Internship: DevSecOps  
Organization: GIR Technologies  
Date: 14 December 2026**  
**Focus:** Identity management and permission-based access to AWS resources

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

## 6. Practical session summary

| Order | Practical activity | What to verify |
|---|---|---|
| 1 | Create a practice IAM user | User appears in the IAM Users list |
| 2 | Create a group and add the user | User membership is visible |
| 3 | Create or review an IAM policy | Actions and resources are correctly scoped |
| 4 | Attach a policy to the intended identity | Permissions summary is correct |
| 5 | Create and review an IAM role | Trusted entity and permissions are correct |
| 6 | Test access and review permissions | Required action works; unrelated access is not granted |

> **Lab safety:** Use only an AWS account you are authorized to use. Never commit passwords, access keys, secret keys or personal access tokens. Remove or blur account IDs, email addresses and personal details from screenshots before uploading them.

## 7. Key takeaways
- IAM controls access to AWS resources.
- Users represent identities; groups organize users with common permissions.
- Roles provide temporary permissions to trusted principals.
- Policies define allowed and denied actions on resources.
- Least privilege reduces unnecessary access and improves security.

## 8. Useful AWS documentation
- [What is IAM? — AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
- [IAM users](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users.html)
- [IAM user groups](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_groups.html)
- [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)
- [IAM policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html)
- [Security best practices in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)

---

