# Task 02 – AWS Account Setup and IAM

## Internship Details

- **Company:** Skill Nexis
- **Course:** Cloud Computing with AWS
- **Week:** Week 1
- **Task:** AWS Account Setup and IAM
- **Status:** Practical activities completed.

---

## 1. Objective

The objective of this task was to understand AWS account security and Identity and Access Management (IAM).

The practical activities included:
- Verifying root account security.
- Checking Multi-Factor Authentication (MFA).
- Creating an IAM user.
- Enabling MFA for the IAM user.
- Creating an IAM group.
- Creating and attaching a custom IAM policy.
- Exploring IAM roles and permissions.

## 2. AWS Root Account Security

I accessed my existing AWS account using the root user.

### Security Verification

| Security Check | Result |
|---|---|
| Root account MFA | Enabled |
| Root access keys | No active access keys |
| Root authentication | Verified |

The existing root MFA configuration was retained without making unnecessary changes.

A passkey was used for root account authentication.

## 3. IAM User Creation

Created an IAM user with the following details:

| Field | Value |
|---|---|
| Username | cloud-intern |
| Console Access | Enabled |
| MFA | Enabled |
| Access Keys | Not created |

The IAM user was created successfully.

The AWS-managed `IAMUserChangePassword` policy was attached directly to the user.

## 4. IAM User MFA Configuration

Configured a passkey MFA device for the IAM user.

### Implementation

1. Opened AWS IAM Console.
2. Navigated to IAM Users.
3. Selected `cloud-intern`.
4. Opened Security Credentials.
5. Selected Assign MFA Device.
6. Registered a passkey.
7. Verified successful registration.

**Result:** Passkey MFA device successfully assigned.

## 5. IAM Group Creation

Created an IAM group named:

`S3-Interns`

Added the IAM user `cloud-intern` to this group.

### Group Details

| Field | Value |
|---|---|
| Group Name | S3-Interns |
| Members | cloud-intern |
| Group Creation | Successful |

## 6. Custom IAM Policy

Created a customer-managed IAM policy named:

`S3-Internship-Limited-Access`

Attached the policy to the `S3-Interns` group.

The policy was configured to provide the following permissions for the internship S3 bucket:

- `s3:ListAllMyBuckets`
- `s3:ListBucket`
- `s3:GetBucketLocation`
- `s3:GetObject`
- `s3:PutObject`

The resource ARN was updated to match the actual bucket:

`arn:aws:s3:::skillnexis-week1-s3-08`

Object resource:

`arn:aws:s3:::skillnexis-week1-s3-08/*`

The policy does not grant object deletion permissions.

### Permission Verification

Verified that the custom policy appeared under:

- IAM → User Groups → S3-Interns → Permissions.
- IAM → Users → cloud-intern → Permissions.

The IAM user received the custom policy through group membership.

## 7. IAM Roles Exploration

Explored the IAM Roles section in AWS Management Console.

Observed existing AWS service-linked roles, including:

- AWSServiceRoleForRDS
- AWSServiceRoleForResourceExplorer
- AWSServiceRoleForSupport
- AWSServiceRoleForTrustedAdvisor

Also observed an EC2-trusted role named `role1`.

Opened AWSServiceRoleForSupport and explored its permissions and role information.

Detailed inspection of `role1` was skipped.

## 8. IAM and S3 Permission Testing

Logged in successfully using the `cloud-intern` IAM user.

Performed the following tests:

| Test | Result |
|---|---|
| IAM user login | Successful |
| Open S3 service | Successful |
| View internship bucket | Successful |
| View existing objects | Successful |
| Upload iam-access-test.txt | Successful |
| Delete permission restriction | Not conclusively verified |

### Delete Permission Test

During the delete operation, AWS displayed a warning that the IAM user did not have `s3:GetBucketVersioning` permission.

The delete operation was cancelled without deleting the test file.

The IAM policy does not include `s3:DeleteObject`, so object deletion permission was not granted.

## 9. S3 Public Access Security Verification

During the IAM and S3 mini project:

1. Temporarily configured public-read access for `index.html` and `style.css`.
2. Tested both files successfully using an Incognito browser.
3. Removed the public bucket policy after testing.
4. Enabled Block All Public Access again.

### Final Security Configuration

| Setting | Final Status |
|---|---|
| Block all public access | Enabled |
| Public bucket policy | Removed |
| Public ACL access | Blocked |
| IAM custom policy | Attached |

## 10. Security Best Practices Followed

- Enabled MFA for the root account.
- Verified that root access keys were not active.
- Enabled passkey MFA for the IAM user.
- Avoided creating unnecessary access keys.
- Used a dedicated IAM group.
- Used a custom IAM policy instead of granting broad administrator permissions.
- Restricted public access after testing.
- Avoided sharing passwords and authentication information.

## 11. Practical Completion Status

| Activity | Status |
|---|---|
| AWS account access | Completed |
| Root MFA verification | Completed |
| Root access key verification | Completed |
| IAM user creation | Completed |
| IAM user MFA | Completed |
| IAM group creation | Completed |
| Custom IAM policy creation | Completed |
| Policy attachment | Completed |
| User permission verification | Completed |
| IAM Roles exploration | Completed |
| Detailed EC2 role inspection | Skipped |
| S3 bucket access test | Successful |
| S3 upload permission test | Successful |
| Delete permission test | Inconclusive |
| Final S3 public access cleanup | Completed |

## 12. Screenshots

The following implementation screenshots are maintained in the repository:

1. Root account security verification.
2. IAM user creation.
3. IAM user MFA registration.
4. IAM group creation.
5. IAM group permissions.
6. IAM user permissions.
7. IAM Roles list.
8. IAM Role details.

Screenshot directory: `screenshots/`

## 13. Learning Outcomes

After completing this practical, I learned:

- How to verify AWS root account security.
- How to configure MFA using passkeys.
- How to create IAM users.
- How to create IAM groups.
- How to create and attach custom IAM policies.
- How permissions are inherited through groups.
- How to test S3 access using an IAM user.
- How IAM roles are used by AWS services.
- Why least-privilege access is important.

---

**Internship:** Skill Nexis  
**Course:** Cloud Computing with AWS  
**Week:** 1  
**Task:** 02 – AWS Account Setup and IAM