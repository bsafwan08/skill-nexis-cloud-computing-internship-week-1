# IAM Implementation – AWS Mini Project

## 1. Objective

The objective of this practical was to create an IAM user, configure MFA, create an IAM group, and assign limited S3 permissions through a custom IAM policy.

## 2. AWS IAM Resources

| Resource | Name |
|---|---|
| IAM User | `cloud-intern` |
| IAM Group | `S3-Interns` |
| Custom IAM Policy | `S3-Internship-Limited-Access` |
| AWS Region | `ap-south-1` (Mumbai) |

## 3. IAM User Creation

Created an IAM user named `cloud-intern`.

### Configuration

- Configured AWS Management Console access.
- Configured MFA for additional account security.
- No IAM access keys were created for this user.

## 4. IAM Group Creation

Created an IAM group named `S3-Interns`.

The `cloud-intern` user was added to this group to manage permissions through group membership.

## 5. Custom IAM Policy

Created a customer-managed policy named:

`S3-Internship-Limited-Access`

The policy was designed to provide limited access to the internship S3 bucket.

### Permissions Granted

| IAM Action | Purpose |
|---|---|
| `s3:ListAllMyBuckets` | List bucket names |
| `s3:ListBucket` | View bucket contents |
| `s3:GetBucketLocation` | View bucket region |
| `s3:GetObject` | Read or download objects |
| `s3:PutObject` | Upload objects |

### Resource Scope

The bucket used for this project was:

`arn:aws:s3:::skillnexis-week1-s3-08`

The object resource was:

`arn:aws:s3:::skillnexis-week1-s3-08/*`

The policy does not grant `s3:DeleteObject` permission.

## 6. Policy Attachment

1. Opened the IAM Console.
2. Opened the `S3-Interns` group.
3. Attached the custom policy.
4. Confirmed that the policy appeared in the group's permissions.
5. Confirmed that `cloud-intern` was a member of the group.

## 7. IAM Permission Testing

Logged in using the `cloud-intern` IAM account and tested access.

| Test | Result |
|---|---|
| IAM user login | Successful |
| Open S3 service | Successful |
| View internship bucket | Successful |
| View existing objects | Successful |
| Upload `iam-access-test.txt` | Successful |
| Delete restriction | Not conclusively verified |

During the delete test, AWS displayed a warning about missing `s3:GetBucketVersioning` permission. The operation was cancelled, and the test object was not deleted.

## 8. Security Considerations

- Used a separate IAM user for practical testing.
- Enabled MFA for the IAM user.
- Managed permissions through an IAM group.
- Followed the principle of least privilege.
- Restricted the custom policy to the internship bucket.
- Did not grant object deletion permissions.
- Did not create IAM access keys for the user.

## 9. Learning Outcomes

Through this practical, I learned:

1. How to create an IAM user.
2. How to configure console access and MFA.
3. How to create an IAM group.
4. How to create a customer-managed IAM policy.
5. How to attach policies to IAM groups.
6. How to test S3 permissions using an IAM user.
7. Why least-privilege access is important.

---

**Internship:** Skill Nexis  
**Course:** Cloud Computing with AWS  
**Week:** 1  
**Project:** IAM & S3 Hands-On Project