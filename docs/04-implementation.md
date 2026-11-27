# AWS IAM Security Implementation
## Enterprise IAM Implementation and Enforcement

**Author:** Aayush Bhatt  
**Environment:** Udacity AWS Lab  
**AWS Region:** `us-east-1`  
**Implementation Method:** AWS Management Console & CloudFormation

---

## 1. Implementation Overview

This phase focused on translating the organizational Access Control Matrix (ACM) into AWS IAM security configurations.

The implementation involved:

- Provisioning AWS infrastructure using CloudFormation.
- Modifying IAM policies to enforce least privilege.
- Configuring IAM role-policy associations.
- Implementing tag-based S3 authorization.
- Applying regional access restrictions.
- Preparing role-based functional testing.

---

## 2. Infrastructure Deployment

AWS CloudFormation was used to provision the project environment.

### CloudFormation Stacks

| Stack | Purpose |
|-------|---------|
| `iam-roles` | Creates enterprise IAM roles |
| `iam-policies` | Creates IAM permission policies |
| `config-deps` | Deploys AWS Config and Lambda dependencies |
| `resources` | Creates project S3 buckets |

### S3 Resources

Two S3 buckets were provisioned:

**Analytics Report Bucket**

`analytics-report-bucket-004063480796`

Used to store reports with different security classifications.

**Legacy Developer Bucket**

`legacy-developer-bucket-004063480796`

Used to demonstrate role-based access to objects through IAM tag conditions.

---

## 3. IAM Policy Configuration

Four IAM policies were reviewed and updated according to the ACM.

| IAM Policy | Purpose |
|------------|---------|
| `enterprise-analyst-policy` | Controls Analyst access to approved S3 objects |
| `enterprise-developer-policy` | Controls Developer access to S3, EC2, and CloudWatch |
| `enterprise-finance-policy` | Provides required financial visibility |
| `enterprise-restrictions-policy` | Enforces regional restrictions |

### Key Implementation Decisions

**Resource-Level Permissions**

- `s3:ListAllMyBuckets` allows listing S3 bucket names.
- `s3:ListBucket` allows listing objects inside authorized buckets.
- `s3:GetObject` allows downloading authorized objects.
- `s3:PutObject` allows uploading objects when policy conditions are satisfied.

**Tag-Based Authorization**

- `s3:ExistingObjectTag/Role` controls access to existing role-tagged objects.
- `s3:ExistingObjectTag/Stage` controls access to approved analytics reports.
- `s3:RequestObjectTag/Role` validates the tag supplied during object uploads.

**Tagged Upload Support**

The S3 upload workflow required both:

- `s3:PutObject`
- `s3:PutObjectTagging`

These permissions were configured with tag-based conditions to support authorized uploads.

---

## 4. IAM Role Configuration

Three enterprise IAM roles were configured.

| IAM Role | Attached Policies |
|----------|-------------------|
| `enterprise-analyst-role` | Analyst Policy + Restrictions Policy |
| `enterprise-developer-role` | Developer Policy + Restrictions Policy |
| `enterprise-finance-role` | Finance Policy + Restrictions Policy |

### Security Design

Each role has:

1. A dedicated permissions policy defining authorized operations.
2. A shared restrictions policy enforcing organizational regional controls.

This approach separates business permissions from common security restrictions.

---

## 5. S3 Object Tagging

Amazon S3 object tags were used to enforce attribute-based access control.

### Analytics Report Bucket

| Object | Tag | Intended Access |
|--------|-----|-----------------|
| `obfuscated.txt` | `Stage=ObfuscatedReportReady` | Analyst download allowed |
| `non_obfuscated.txt` | `Stage=NonObfuscatedReport` | Analyst download denied |

### Legacy Developer Bucket

| Object | Required Tag | Intended Access |
|--------|--------------|-----------------|
| `analyst.txt` | `Role=analyst` | Analyst read/write |
| `developer.txt` | `Role=developer` | Developer read/write |

### Security Consideration

Object listing and object downloading are separate IAM permissions.

A role may be able to view an object's filename without being authorized to download its contents.

---

## 6. Regional Access Restrictions

The `enterprise-restrictions-policy` was attached to all three roles.

### Approved AWS Regions

- `us-east-1`
- `us-east-2`
- `us-west-1`
- `us-west-2`

The policy uses explicit-deny conditions to restrict covered operations outside approved Regions.

Regional restrictions must account for AWS global services and the behavior of `aws:RequestedRegion`.

---

## 7. Implementation Challenges

### Challenge 1: S3 Bucket Listing

**Issue:** The Analyst role could not list objects inside the analytics bucket.

**Resolution:** Added the required `s3:ListBucket` permission with the appropriate bucket-level ARN.

### Challenge 2: Tagged S3 Upload

**Issue:** Uploading `analyst.txt` with `Role=analyst` returned Access Denied.

**Resolution:** Added `s3:PutObjectTagging` to support the tagged upload operation.

**Result:** The Analyst upload succeeded.

### Challenge 3: IAM Resource Scoping

**Issue:** Some object-level permissions initially referenced bucket-level ARNs.

**Resolution:** Corrected object permissions to use ARNs ending in `/*`.

---

## 8. Implementation Validation

The following controls were prepared for functional verification:

- Analyst S3 access restrictions.
- Developer S3, EC2, and CloudWatch permissions.
- Finance Cost Explorer access.
- IAM role-policy associations.
- Shared regional restrictions.

Validation results and screenshots are documented separately.

---

## 9. Security Outcome

The implementation demonstrates how enterprise access requirements can be translated into AWS IAM configurations using:

- Least-privilege permissions.
- Role-based access control.
- Attribute-based S3 authorization.
- Resource-specific IAM permissions.
- Shared organizational restrictions.

The project was implemented in a Udacity-provided AWS educational environment.

---

**Next:** `05-security-testing.md`
