# Lessons Learned & Security Engineering Insights

**Project:** Enterprise IAM Implementation and Enforcement  
**Author:** Aayush Bhatt  
**Environment:** Udacity AWS Lab

---

## 1. Overview

Implementing enterprise IAM controls reinforced an important security engineering principle:

**A correctly written IAM policy does not necessarily mean access will work as expected.**

Effective IAM security requires understanding authorization logic, resource scoping, conditional permissions, and practical validation.

This document summarizes the key technical lessons and troubleshooting experiences from the project.

---

## 2. Key Technical Learnings

### 2.1 IAM Actions and Resource ARNs

AWS IAM actions require compatible resource ARNs.

For example:

- `s3:ListAllMyBuckets` uses `Resource: "*"`.
- `s3:ListBucket` uses bucket-level ARNs.
- `s3:GetObject` uses object-level ARNs ending in `/*`.

**Lesson:** Incorrect resource scoping can prevent legitimate operations even when the required IAM action is present.

### 2.2 Listing Objects vs. Accessing Objects

S3 separates bucket listing permissions from object access permissions.

A user may see an object's filename but still be unable to download it.

**Lesson:** Resource discovery and resource access are separate authorization decisions.

### 2.3 Attribute-Based Access Control

S3 object tags were used to enforce granular permissions.

Examples:

- `Role=analyst`
- `Role=developer`
- `Stage=ObfuscatedReportReady`

**Lesson:** ABAC supports access separation within shared resources without requiring a dedicated bucket for every role.

### 2.4 Tagged S3 Uploads

An Analyst upload initially failed despite the correct destination bucket and object tag.

**Finding:** The upload required both `s3:PutObject` and `s3:PutObjectTagging`.

**Resolution:** Updated the IAM policy to support tagged uploads.

**Lesson:** IAM permissions must account for the API operations performed by the actual application or AWS Console workflow.

### 2.5 Explicit Deny and Regional Restrictions

A shared restrictions policy was attached to all enterprise roles.

**Lesson:** Explicit Deny overrides applicable Allow permissions.

Regional restrictions also require careful consideration of AWS global services and condition-key behavior.

---

## 3. AWS Config Troubleshooting

### Problem

The custom AWS Config rule initially displayed no compliance results for the intentionally non-compliant IAM policy.

### Investigation

The troubleshooting process included:

1. Verifying AWS Config recording.
2. Confirming IAM policy resource types were monitored.
3. Reviewing Lambda configuration and CloudWatch logs.
4. Inspecting the AWS Config rule trigger.
5. Checking whether the problematic IAM policy appeared in AWS Config Resources.
6. Re-evaluating the compliance rule.

### Outcome

The problematic IAM policy eventually appeared in AWS Config Resources.

A subsequent evaluation identified the policy under the non-compliant results.

**Lesson:** Compliance monitoring depends on successful resource recording, event processing, and evaluation reporting.

---

## 4. Security Architecture Insights

| Security Principle | Practical Learning |
|--------------------|--------------------|
| Least Privilege | Grant only permissions required by business responsibilities |
| RBAC | Separate access through dedicated IAM roles |
| ABAC | Use resource attributes to enforce granular authorization |
| Defense in Depth | Combine permissions with organizational restrictions |
| Default Deny | Unapproved actions remain denied unless another policy grants access |
| Continuous Monitoring | Detect policy violations through automated evaluations |
| Evidence-Based Validation | Confirm expected security behavior through testing |

---

## 5. Challenges and Improvements

### Challenges Encountered

- Incorrect S3 resource ARNs.
- Missing bucket-listing permissions.
- Tagged object upload failures.
- AWS Config resource discovery delays.
- Missing compliance evaluation results.

### Potential Improvements

- Implement automated IAM policy testing.
- Strengthen object-tag modification restrictions.
- Extend Lambda evaluation to support wildcard resources.
- Report both compliant and non-compliant evaluations.
- Enable SNS notifications for compliance violations.
- Introduce Infrastructure-as-Code validation.

---

## 6. Final Reflection

This project strengthened my understanding of AWS IAM security architecture through practical implementation and troubleshooting.

The most valuable takeaway was learning to approach IAM issues systematically:

**Understand the requirement → Inspect the policy → Identify the authorization issue → Apply a targeted correction → Validate the result.**

The project demonstrates how access-control requirements can be translated into technical security configurations and supported through functional testing.

---

**Project:** Udacity Security Architect Nanodegree  
**Focus:** Enterprise Identity and Access Control
