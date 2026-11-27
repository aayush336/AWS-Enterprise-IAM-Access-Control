# Enterprise IAM Implementation and Enforcement
## Project Overview & Business Requirements

**Author:** Aayush Bhatt  
**Program:** Udacity Security Architect Nanodegree  
**Environment:** Udacity AWS Lab  
**Focus:** Cloud IAM Security Architecture

---

## 1. Business Context

An enterprise organization requires secure access to AWS resources across multiple departments.

The existing IAM environment contains excessive permissions, inconsistent resource restrictions, and potential unauthorized access risks.

The objective is to redesign IAM permissions according to an organizational **Access Control Matrix (ACM)** while maintaining necessary business functionality.

## 2. Security Objectives

The project focuses on five security objectives:

1. **Least Privilege:** Grant only permissions required for each business role.
2. **Role-Based Access Control:** Separate access according to organizational responsibilities.
3. **Attribute-Based Access Control:** Enforce S3 object access using resource tags.
4. **Regional Restrictions:** Restrict covered AWS operations to approved Regions.
5. **Continuous Compliance:** Detect IAM policies referencing restricted resources.

## 3. Organizational Access Requirements

Three enterprise IAM roles were defined.

| Resource / Service | Analyst | Developer | Finance |
|--------------------|---------|-----------|---------|
| Analytics Reports | Read approved reports | No access | No access |
| Legacy Developer Bucket | Read/Write (Role=analyst) | Read/Write (Role=developer) | No access |
| S3 Bucket Listing | Allowed | Allowed | Denied |
| Amazon EC2 | No access | Read-only | No access |
| Amazon CloudWatch | No access | Read-only | No access |
| AWS Cost Explorer | No access | No access | Allowed |
| Outside Approved Regions | Denied* | Denied* | Denied* |

*Regional restrictions apply to operations covered by the shared restrictions policy.*

### Approved AWS Regions

- `us-east-1`
- `us-east-2`
- `us-west-1`
- `us-west-2`

## 4. Implementation Approach

The project followed a structured security engineering workflow.

### Phase 1: Infrastructure Deployment
- Provisioned AWS resources using CloudFormation.
- Created enterprise IAM roles, policies, and S3 buckets.

### Phase 2: IAM Policy Remediation
- Assessed existing permissions against the ACM.
- Removed unnecessary permissions.
- Implemented resource-specific and tag-based conditions.
- Associated permissions and restrictions policies with IAM roles.

### Phase 3: Access Validation
- Assumed individual enterprise IAM roles.
- Tested permitted and restricted operations.
- Captured AWS Console evidence.

### Phase 4: Compliance Monitoring
- Configured a custom AWS Lambda compliance evaluator.
- Integrated Lambda with AWS Config.
- Evaluated an intentionally non-compliant IAM policy.

### Phase 5: Security Documentation
- Created an organizational IAM architecture diagram.
- Documented access requirements, policy decisions, and testing evidence.

## 5. Security Architecture Principles

| Principle | Implementation |
|-----------|----------------|
| Least Privilege | Permissions limited according to the ACM |
| Separation of Duties | Dedicated IAM roles for Analyst, Developer, and Finance |
| ABAC | S3 object access based on `Role` and `Stage` tags |
| Defense in Depth | Role permissions combined with regional restrictions |
| Continuous Monitoring | AWS Config and Lambda policy evaluation |
| Auditability | Functional testing and screenshot evidence |

## 6. Project Outcomes

The implementation demonstrates:

- IAM policies aligned with organizational access requirements.
- Role-specific access to AWS services and resources.
- Tag-based S3 authorization.
- Troubleshooting of IAM permission failures.
- AWS Config detection of a restricted-resource policy.
- Security architecture documentation and validation evidence.

## 7. Project Scope

This project was implemented in a **Udacity-provided AWS educational environment**.

It simulates enterprise IAM security operations and demonstrates hands-on security architecture concepts.

The implementation is not a production deployment.

---

**Next:** 02-access-control-matrix.md
