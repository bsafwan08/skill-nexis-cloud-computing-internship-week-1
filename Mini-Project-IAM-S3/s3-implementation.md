# S3 Implementation – AWS Mini Project

## 1. Objective

The objective of this practical was to create an Amazon S3 bucket, upload static files, explore bucket permissions, and test public access using an S3 bucket policy.

## 2. AWS S3 Configuration

| Configuration | Value |
|---|---|
| Service | Amazon S3 |
| Bucket Type | General Purpose |
| Bucket Name | `skillnexis-week1-s3-08` |
| AWS Region | `ap-south-1` (Mumbai) |

## 3. S3 Bucket Creation

Created a general-purpose S3 bucket named:

`skillnexis-week1-s3-08`

The bucket was created in the Mumbai AWS Region.

## 4. File Upload

Uploaded the following files to the S3 bucket:

| File Name | Purpose |
|---|---|
| `index.html` | Sample HTML page |
| `style.css` | CSS styling |
| `iam-access-test.txt` | IAM upload permission testing |

The first two files were used for the public-access practical. The text file was uploaded while testing permissions through the `cloud-intern` IAM user.

## 5. Public Access Configuration

Initially, the bucket was configured with Block All Public Access enabled.

For the public-access practical, the settings were temporarily modified to allow the required bucket policy.

A bucket policy was added to grant public read access only to these two objects:

- `index.html`
- `style.css`

The policy used the `s3:GetObject` permission.

## 6. Public Access Testing

### Testing Steps

1. Opened the S3 bucket.
2. Selected the required objects.
3. Configured the temporary bucket policy.
4. Opened the object URLs in an Incognito browser window.
5. Checked whether both files could be accessed.

### Result

Both `index.html` and `style.css` opened successfully in the Incognito browser.

This confirmed that the temporary public-read configuration worked.

## 7. Final Security Configuration

After completing the practical:

1. Removed the temporary public bucket policy.
2. Restored Block All Public Access.
3. Confirmed that the bucket policy was empty.

### Final Configuration

| Security Setting | Final State |
|---|---|
| Block All Public Access | Enabled |
| Public Bucket Policy | Removed |
| Public Object Access | Not enabled |
| Bucket | Private by default |

## 8. IAM Integration

The S3 bucket was also used to test the custom IAM policy assigned to the `cloud-intern` user through the `S3-Interns` group.

The user successfully:

- Opened the S3 service.
- Viewed the internship bucket.
- Viewed existing objects.
- Uploaded `iam-access-test.txt`.

The delete permission restriction was not conclusively verified because the delete operation was cancelled after AWS displayed a warning about missing `s3:GetBucketVersioning` permission.

## 9. Security Considerations

- Keep S3 buckets private by default.
- Enable Block All Public Access when public access is not required.
- Grant only the permissions needed for a task.
- Avoid unnecessary public bucket policies.
- Remove temporary permissions after testing.
- Use IAM policies to control user access.
- Review bucket permissions regularly.

## 10. Learning Outcomes

Through this practical, I learned:

1. How to create an S3 general-purpose bucket.
2. How to upload files to S3.
3. How to configure an S3 bucket policy.
4. How to test public object access using an Incognito browser.
5. How Block Public Access protects S3 resources.
6. How IAM permissions control access to S3.
7. Why restoring secure settings after testing is important.

---

**Internship:** Skill Nexis  
**Course:** Cloud Computing with AWS  
**Week:** 1  
**Project:** IAM & S3 Hands-On Project