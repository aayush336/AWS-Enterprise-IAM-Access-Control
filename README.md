# 🔐 Enterprise AWS IAM | Access Control & Compliance Enforcement

### AWS IAM • Least Privilege • RBAC • ABAC • AWS Config • Lambda

**Author:** Aayush Bhatt  
**Program:** Udacity Security Architect Nanodegree  
**Project:** Enterprise IAM Implementation and Enforcement  
**Environment:** AWS Educational Lab

---

## 📌 Project Overview

Designed and implemented an enterprise-style **Identity and Access Management (IAM) security solution** in AWS as part of the Udacity Security Architect Nanodegree.

The project focuses on identifying excessive permissions, enforcing least-privilege access, implementing tag-based authorization, and monitoring IAM policy compliance.

### 🎯 Key Objectives

- Enforce least-privilege access using an Access Control Matrix (ACM).
- Implement role-based and attribute-based access controls.
- Restrict unauthorized AWS Region usage.
- Validate IAM permissions through role assumption.
- Detect non-compliant IAM policies using AWS Config and Lambda.

---

## 🏗️ Architecture & Technologies

<img width="480" height="320" alt="architecture diagram" src="https://github.com/user-attachments/assets/1b5f1eb9-4c33-4e14-aaa1-29308801277b" />


**AWS Services:** IAM | S3 | EC2 | CloudWatch | AWS Config | Lambda | CloudFormation

Three enterprise IAM roles were configured:

| IAM Role | Authorized Access |
|----------|-------------------|
| **Analyst** | Read approved analytics reports; read/write Analyst-tagged S3 objects |
| **Developer** | Read/write Developer-tagged S3 objects; read EC2 and CloudWatch |
| **Finance** | Access AWS Cost Explorer |

A shared IAM restrictions policy enforces regional controls across all three roles.

### Security Architecture

The architecture documents IAM role-policy relationships, resource permissions, and regional restrictions.

---

## 🔒 Security Controls Implemented

| Security Control | Implementation |
|------------------|----------------|
| **Least Privilege** | IAM permissions aligned with the organizational ACM |
| **RBAC** | Dedicated Analyst, Developer, and Finance IAM roles |
| **ABAC** | S3 object access controlled using resource tags |
| **Regional Restrictions** | Explicit Deny for covered operations outside approved AWS Regions |
| **Compliance Monitoring** | AWS Config custom rule backed by Lambda |

### Example: Tag-Based S3 Authorization

Analyst access to approved reports is controlled using:

```json
"Condition": {
  "StringEquals": {
    "s3:ExistingObjectTag/Stage": "ObfuscatedReportReady"
  }
}
```

This ensures that the relevant permission applies only to objects carrying the approved classification tag.

---

## 🧪 Security Testing & Validation

IAM permissions were tested by assuming enterprise roles in the AWS Management Console.

**Key validation scenarios:**

- Analyst access to approved and restricted analytics reports.
- Successful upload of Analyst-tagged S3 objects.
- Developer access to EC2 security groups and CloudWatch metrics.
- Developer-tagged object upload and download.
- Finance access to AWS Cost Explorer.
- Detection of an intentionally non-compliant IAM policy.

### AWS Config Compliance Detection

Implemented a custom Lambda-backed AWS Config rule to identify IAM policies referencing restricted resources.

**Rule:** `ConfigRulePolicyEnforcement`

**Test Policy:** `bad-policy-that-breaks-enterprise-restrictions`

**Observed Result:** `NON_COMPLIANT`

---

## 🔧 Troubleshooting Highlights

During implementation, investigated and resolved:

1. **S3 Access Denied:** Corrected bucket-level and object-level IAM permissions.
2. **Tagged Upload Failure:** Identified missing `s3:PutObjectTagging` permission.
3. **AWS Config Evaluation:** Investigated missing resource recordings and compliance results.

These exercises reinforced practical understanding of IAM policy evaluation, resource-level permissions, and cloud security troubleshooting.

---

## 📚 Key Learnings

- Designing least-privilege IAM policies from business requirements.
- Understanding IAM actions, resource ARNs, and conditional permissions.
- Implementing RBAC and tag-based ABAC.
- Troubleshooting authorization failures.
- Validating IAM configurations through functional testing.
- Monitoring security policy violations using AWS Config and Lambda.

---

## 🚀 Future Enhancements

- SNS notifications for compliance violations.
- Automated IAM policy validation.
- Enhanced Lambda compliance evaluation.
- Stronger S3 object-tag integrity controls.

---

## ⚠️ Disclaimer

This project was implemented in a **Udacity-provided AWS educational environment** to simulate enterprise IAM security operations.

It demonstrates hands-on cloud security engineering and architecture concepts, not a production deployment.

---

**Developed by Aayush Bhatt | Udacity Security Architect Nanodegree**
