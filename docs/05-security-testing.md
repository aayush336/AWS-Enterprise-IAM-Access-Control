# IAM Security Testing & Validation

**Project:** Enterprise IAM Implementation and Enforcement  
**Author:** Aayush Bhatt  
**Environment:** Udacity AWS Lab  
**Testing Method:** AWS Management Console (Assumed IAM Roles)

---

## 1. Testing Objective

Validate that IAM policies enforce the organizational Access Control Matrix (ACM) through functional testing.

The testing focuses on:

- Authorized and unauthorized resource access.
- Role-based access control (RBAC).
- Tag-based authorization (ABAC).
- Least-privilege enforcement.
- AWS service-level permissions.

Each test is performed using the corresponding assumed IAM role.

---

## 2. Analyst Role Testing

**Role:** `enterprise-analyst-role`

| Test ID | Test Scenario | Expected Result | Status |
|---------|---------------|-----------------|--------|
| A01 | Download `obfuscated.txt` | Allowed | Evidence captured; review pending |
| A02 | Download `non_obfuscated.txt` | Denied | Evidence captured; review pending |
| A03 | Upload `analyst.txt` with `Role=analyst` | Allowed | PASS |

### Key Security Controls

- Approved analytics reports require `Stage=ObfuscatedReportReady`.
- Legacy developer objects require `Role=analyst`.
- Object listing does not automatically grant download access.

### Troubleshooting Evidence

**Issue:** Analyst object upload initially returned `AccessDenied`.

**Finding:** The tagged upload required `s3:PutObjectTagging` in addition to `s3:PutObject`.

**Resolution:** Updated the Analyst IAM policy to support tagged uploads.

**Observed Result:** Upload completed successfully.

---

## 3. Developer Role Testing

**Role:** `enterprise-developer-role`

| Test ID | Test Scenario | Expected Result | Status |
|---------|---------------|-----------------|--------|
| D01 | Access CloudWatch metric | Allowed | Evidence captured; review pending |
| D02 | View EC2 security group | Allowed | Evidence captured; review pending |
| D03 | Upload `developer.txt` with `Role=developer` | Allowed | Evidence captured; review pending |
| D04 | Download `developer.txt` | Allowed | Evidence captured; review pending |

### Key Security Controls

- S3 object access is restricted using `Role=developer`.
- EC2 access is limited to descriptive operations.
- CloudWatch access supports monitoring and read operations.
- Analytics report object access is not granted.

---

## 4. Finance Role Testing

**Role:** `enterprise-finance-role`

| Test ID | Test Scenario | Expected Result | Status |
|---------|---------------|-----------------|--------|
| F01 | View current usage in AWS Cost Explorer | Allowed | Evidence captured; review pending |

### Key Security Controls

- Finance access is restricted to the required financial functionality.
- S3, EC2, and CloudWatch access are not granted by the Finance permissions policy.

---

## 5. Test Evidence

The project includes AWS Console screenshots for the required validation scenarios.

### Evidence Requirements

Each screenshot should clearly display:

1. The assumed IAM role name.
2. The AWS service or resource being tested.
3. The operation or relevant result.
4. Successful access or an authorization failure, as applicable.

### Evidence Organization

Screenshots are organized into:

- `screenshots/analyst-testing/`
- `screenshots/developer-testing/`
- `screenshots/finance-testing/`

The screenshot files will be linked after their filenames and contents are verified.

---

## 6. Security Findings

| Finding | Security Significance |
|---------|-----------------------|
| Missing `s3:ListBucket` | Prevented authorized bucket browsing |
| Incorrect S3 resource ARN | Prevented object-level authorization |
| Missing tagging permission | Blocked authorized tagged uploads |
| Object tag conditions | Enabled granular access restrictions |
| Role assumption | Supported functional authorization testing |

---

## 7. Validation Summary

The project demonstrates a structured approach to IAM security testing:

1. Define expected permissions using the ACM.
2. Assume the relevant IAM role.
3. Perform the required AWS operation.
4. Compare actual behavior with expected authorization.
5. Capture evidence.
6. Troubleshoot and remediate unexpected results.

**Validation status:** The Analyst tagged upload was confirmed successful. Other individual test results are awaiting final evidence review before being marked PASS.

---

## 8. Conclusion

IAM functional testing is essential because a syntactically valid policy does not guarantee correct authorization behavior.

This project demonstrates practical IAM troubleshooting, tag-based access control, and security validation within an AWS educational environment.

---

**Next:** `06-aws-config-compliance.md`
