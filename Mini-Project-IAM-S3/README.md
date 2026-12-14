# IAM & S3 Hands-On Project

**Internship:** Skill Nexis – Cloud Computing with AWS  
**Week:** 1 – Introduction to Cloud Computing & AWS Basics

## 1. Project Objective

The objective of this mini project was to create an IAM user with specific permissions, create an S3 bucket, upload static files, and configure and test public access using an S3 bucket policy.

## 2. AWS Resources Used

| Resource | Name |
|---|---|
| IAM User | `cloud-intern` |
| IAM Group | `S3-Interns` |
| IAM Policy | `S3-Internship-Limited-Access` |
| S3 Bucket | `skillnexis-week1-s3-08` |
| AWS Region | `ap-south-1` (Mumbai) |

## 3. IAM Implementation

1. Created an IAM user named `cloud-intern`.
2. Configured console access and MFA.
3. Created an IAM group named `S3-Interns`.
4. Created a custom policy named `S3-Internship-Limited-Access`.
5. Attached the custom policy to the IAM group.
6. Added `cloud-intern` to the group.

### IAM Permissions

The custom policy provides:

- `s3:ListAllMyBuckets` – List bucket names.
- `s3:ListBucket` – View the specified bucket's contents.
- `s3:GetBucketLocation` – View the bucket region.
- `s3:GetObject` – Download objects.
- `s3:PutObject` – Upload objects.

The policy does not grant object deletion or bucket administration permissions.

## 4. S3 Bucket Implementation

Created an S3 general-purpose bucket:

`skillnexis-week1-s3-08`

**Region:** `ap-south-1` (Mumbai)

Uploaded the following static files:

- `index.html`
- `style.css`

Also uploaded `iam-access-test.txt` while testing IAM upload permissions.

## 5. Public Access and Bucket Policy Testing

For the public-access practical:

1. Temporarily modified the bucket's Block Public Access settings.
2. Configured a bucket policy granting `s3:GetObject` access only to `index.html` and `style.css`.
3. Tested both object URLs using an Incognito browser.
4. Confirmed that both files opened successfully.

After testing, removed the public bucket policy and restored **Block all public access**.

### Final Security Configuration

- Block all public access: Enabled.
- Public bucket policy: Removed.
- Bucket objects: Private by default.

## 6. IAM Permission Testing

Logged in using the `cloud-intern` IAM account.

| Test | Result |
|---|---|
| IAM user login | Successful |
| Open S3 service | Successful |
| View internship bucket | Successful |
| View existing objects | Successful |
| Upload `iam-access-test.txt` | Successful |
| Delete permission restriction | Not conclusively verified |

The delete confirmation screen displayed a warning about missing `s3:GetBucketVersioning`. The delete operation was cancelled without deleting the test file.

## 7. Security Measures

- Used an IAM group to manage permissions.
- Applied least-privilege access through a custom policy.
- Configured MFA for the IAM user.
- Restricted public-read access to two sample files during testing.
- Restored Block Public Access after testing.
- Did not grant object deletion permissions.

## 8. Learning Outcomes

Through this project, I learned:

1. How to create IAM users and groups.
2. How to create and attach custom IAM policies.
3. How to create an S3 bucket.
4. How to upload static files to S3.
5. How to configure and test an S3 bucket policy.
6. How to test IAM permissions using a separate user account.
7. Why public access and least-privilege permissions matter in AWS security.

## 9. Screenshots

Screenshots of IAM configuration, S3 bucket creation, file uploads, public-access testing, IAM permission testing, and final security settings are stored in the project's `screenshots/` directory.

---

**Internship Company:** Skill Nexis  
**Course:** Cloud Computing with AWS  
**Week:** 1  
**Project:** IAM & S3 Hands-On Project  
**Project Status:** Practical steps completed; delete-restriction test inconclusive.