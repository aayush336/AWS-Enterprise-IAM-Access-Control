# IAM Policy Security Assessment
## Enterprise IAM Implementation and Enforcement

**Author:** Aayush Bhatt  
**Environment:** Udacity AWS Lab  
**Security Focus:** Least Privilege, RBAC, ABAC

---

## 1. Assessment Objective

The objective was to review existing AWS IAM policies, identify excessive or incorrect permissions, and align access controls with the organizational Access Control Matrix (ACM).

Four IAM policies were assessed:

- `enterprise-analyst-policy`
- `enterprise-developer-policy`
- `enterprise-finance-policy`
- `enterprise-restrictions-policy`

---

## 2. Security Assessment Summary

| IAM Policy | Security Concern | Remediation Approach |
|------------|------------------|----------------------|
| Analyst | Incorrect S3 resource ARNs and missing bucket listing permissions | Corrected object ARNs and added scoped bucket listing |
| Developer | Required separation of S3 listing, tagged object access, and monitoring permissions | Implemented resource-specific S3 access and read-only service permissions |
| Finance | Permissions required restriction to financial visibility | Scoped access to AWS billing and Cost Explorer functionality |
| Restrictions | Regional access controls required enforcement | Applied shared regional restrictions across enterprise roles |

---

## 3. Analyst Policy Assessment

### Identified Issues

- `s3:GetObject` initially referenced bucket-level ARNs instead of object-level ARNs.
- Missing `s3:ListBucket` prevented browsing objects.
- Tagged uploads initially failed because the required tagging permission was missing.

### Remediation

- Corrected S3 object resource ARNs using `/*`.
- Added `s3:ListBucket` for authorized buckets.
- Enforced `s3:ExistingObjectTag/Stage` for approved analytics reports.
- Enforced `s3:ExistingObjectTag/Role` for Analyst object downloads.
- Added the required permissions for tagged uploads.

### Security Outcome

The policy was designed to permit authorized Analyst operations while restricting access to objects without the required tags.

---

## 4. Developer Policy Assessment

### Security Requirements

The Developer role requires:

- Read/write access to objects tagged `Role=developer`.
- Read-only EC2 access.
- Read-only CloudWatch access.
- S3 bucket listing permissions.

### Remediation

- Restricted object access to the legacy developer bucket.
- Applied tag-based authorization to object operations.
- Added bucket-level listing permissions.
- Limited EC2 permissions to descriptive operations.
- Limited CloudWatch permissions to monitoring and read operations.

### Security Outcome

The resulting policy separates Developer responsibilities from Analyst and Finance access requirements.

---

## 5. Finance Policy Assessment

### Security Requirements

The Finance role requires access to AWS Cost Explorer without access to unrelated AWS services.

### Remediation Objective

- Permit required Cost Explorer and billing visibility.
- Remove unnecessary S3, EC2, and CloudWatch permissions.
- Preserve applicable regional restrictions.

### Security Outcome

The Finance policy was configured to support financial visibility while limiting unrelated resource access.

---

## 6. Enterprise Restrictions Policy

A shared restrictions policy was associated with all three enterprise roles.

### Approved AWS Regions

- `us-east-1`
- `us-east-2`
- `us-west-1`
- `us-west-2`

### Security Purpose

The restrictions policy uses explicit-deny conditions to prevent covered AWS operations outside approved Regions.

**Important:** Regional enforcement depends on the actual IAM actions and condition keys. Global AWS services require special consideration.

---

## 7. IAM Policy Evaluation Concepts

### Identity-Based Authorization

IAM permissions are evaluated using:

- **Effect:** Allow or Deny
- **Action:** Requested AWS API operation
- **Resource:** Target AWS resource ARN
- **Condition:** Additional authorization requirements

### Explicit Deny

An explicit Deny overrides an applicable Allow.

### Default Deny

Requests without an applicable Allow are denied by default.

### Tag-Based Authorization

Object tags allow permissions to depend on resource attributes.

Example:

```json
"Condition": {
  "StringEquals": {
    "s3:ExistingObjectTag/Role": "developer"
  }
}
```

This condition limits the associated permission to objects tagged `Role=developer`.

---

## 8. Key Lessons Learned

1. IAM actions must use compatible resource ARNs.
2. `s3:ListAllMyBuckets` and `s3:ListBucket` serve different purposes.
3. Tagged uploads can require both `s3:PutObject` and `s3:PutObjectTagging`.
4. Object visibility does not imply permission to download object contents.
5. IAM policy correctness must be established through functional testing.
6. Tag-modification permissions require careful least-privilege design.

---

## 9. Assessment Conclusion

The IAM policy assessment demonstrated how organizational access requirements can be translated into AWS authorization controls.

The implementation focused on reducing unnecessary permissions, enforcing resource-level restrictions, and using object tags for granular authorization.

Functional testing and AWS Console evidence support the validation of these security controls.

---

**Next:** `04-implementation.md`
