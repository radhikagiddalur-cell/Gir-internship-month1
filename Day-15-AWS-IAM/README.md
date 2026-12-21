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

