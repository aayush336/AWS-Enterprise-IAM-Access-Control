# Access Control Matrix (ACM)
## Enterprise AWS IAM Implementation

**Author:** Aayush Bhatt  
**Project:** Enterprise IAM Implementation and Enforcement  
**Environment:** Udacity AWS Lab

---

## 1. Overview

The Access Control Matrix (ACM) defines the permissions required by each organizational IAM role.

The objective is to enforce the **Principle of Least Privilege**, ensuring users can access only the AWS resources necessary for their responsibilities.

Three IAM roles are defined:

- `enterprise-analyst-role`
- `enterprise-developer-role`
- `enterprise-finance-role`

---

## 2. Access Control Matrix

| AWS Resource | Analyst | Developer | Finance |
|--------------|---------|-----------|---------|
| Analytics Report Bucket | Read approved reports | Denied | Denied |
| Legacy Developer Bucket | Read/Write (`Role=analyst`) | Read/Write (`Role=developer`) | Denied |
| S3 Bucket Listing | Allowed | Allowed | Denied |
| Amazon EC2 | Denied | Read-only | Denied |
| Amazon CloudWatch | Denied | Read-only | Denied |
| AWS Cost Explorer | Denied | Denied | Allowed |
| Outside Approved AWS Regions | Explicit Deny* | Explicit Deny* | Explicit Deny* |

*Regional restrictions apply to operations covered by the shared restrictions policy.*

---

## 3. Role-Based Access Requirements

### 3.1 Analyst Role

**IAM Role:** `enterprise-analyst-role`

Authorized permissions:

- List S3 buckets.
- Read analytics reports tagged `Stage=ObfuscatedReportReady`.
- Read objects tagged `Role=analyst` from the legacy developer bucket.
- Upload objects with the required `Role=analyst` tag.

Restricted access:

- EC2
- CloudWatch
- AWS Cost Explorer
- Analytics reports without the approved Stage tag

### 3.2 Developer Role

**IAM Role:** `enterprise-developer-role`

Authorized permissions:

- List S3 buckets.
- Read/write objects tagged `Role=developer`.
- Read EC2 resource information.
- Read CloudWatch monitoring information.

Restricted access:

- Analytics report objects
- AWS Cost Explorer
- Objects tagged only `Role=analyst`

### 3.3 Finance Role

**IAM Role:** `enterprise-finance-role`

Authorized permissions:

- View AWS Cost Explorer information.

Restricted access:

- Amazon S3
- Amazon EC2
- Amazon CloudWatch

---

## 4. Attribute-Based Access Control (ABAC)

S3 object tags provide granular access restrictions.

### Analyst Object Access

| Tag Key | Required Value | Purpose |
|---------|----------------|---------|
| `Role` | `analyst` | Analyst access to legacy developer objects |
| `Stage` | `ObfuscatedReportReady` | Read access to approved analytics reports |

### Developer Object Access

| Tag Key | Required Value | Purpose |
|---------|----------------|---------|
| `Role` | `developer` | Developer access to legacy developer objects |

### IAM Condition Keys

- `s3:ExistingObjectTag/Role`: Evaluates an existing object's Role tag.
- `s3:ExistingObjectTag/Stage`: Evaluates an existing object's Stage tag.
- `s3:RequestObjectTag/Role`: Evaluates the Role tag supplied in a request.

These conditions support attribute-based authorization within shared S3 resources.

---

## 5. Regional Restrictions

The shared `enterprise-restrictions-policy` is attached to all three IAM roles.

### Approved Regions

- `us-east-1`
- `us-east-2`
- `us-west-1`
- `us-west-2`

The policy is intended to explicitly deny covered operations outside these Regions.

**Note:** AWS global services and the scope of `aws:RequestedRegion` require special consideration when designing regional restrictions.

---

## 6. IAM Role and Policy Mapping

| IAM Role | Attached Policies |
|----------|-------------------|
| `enterprise-analyst-role` | `enterprise-analyst-policy`, `enterprise-restrictions-policy` |
| `enterprise-developer-role` | `enterprise-developer-policy`, `enterprise-restrictions-policy` |
| `enterprise-finance-role` | `enterprise-finance-policy`, `enterprise-restrictions-policy` |

Each role has a dedicated permissions policy and a shared regional restrictions policy.

---

## 7. Security Design Principles

| Principle | Implementation |
|-----------|----------------|
| Least Privilege | Permissions derived from ACM requirements |
| RBAC | Separate organizational IAM roles |
| ABAC | Tag-based S3 object authorization |
| Separation of Duties | Restricted cross-role resource access |
| Defense in Depth | Role permissions combined with regional restrictions |
| Default Deny | Access not explicitly granted remains denied unless another applicable policy allows it |

---

## 8. Validation Approach

IAM permissions are validated by assuming each role and testing:

1. Authorized resource access.
2. Unauthorized resource access.
3. Tag-based object restrictions.
4. AWS service-level permissions.
5. Applicable regional restrictions.

AWS Console screenshots provide evidence of the tested permissions.

---

**Next:** `03-iam-policy-assessment.md`
