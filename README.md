🔐 Enterprise AWS IAM Access Control & Compliance Enforcement
AWS IAM | Least Privilege | RBAC | ABAC | AWS Config | Lambda | Cloud Security

Author: Aayush Bhatt
 Project: Enterprise IAM Implementation and Enforcement
 Program: Udacity Security Architect Nanodegree
 Course: Enterprise Identity and Access Control
 Environment: AWS Cloud Lab (Udacity)

📌 1. Project Overview

This project demonstrates the implementation of enterprise Identity and Access Management (IAM) security controls in AWS.

The objective was to assess existing IAM permissions, identify excessive privileges, implement least-privilege access policies, and validate access restrictions against an organizational Access Control Matrix (ACM).

The implementation also incorporates AWS Config and AWS Lambda to detect IAM policies that reference restricted resources.

The project was completed in a simulated enterprise environment provided through Udacity.

🎯 2. Business Problem

Organizations frequently face security risks caused by:

Excessive IAM permissions
Improper access to sensitive resources
Inadequate separation of duties
Unrestricted access across AWS Regions
Insufficient monitoring of IAM policy changes

These weaknesses can increase the risk of unauthorized access and security policy violations.

Project Objectives
Implement least-privilege IAM permissions.
Enforce role-based and attribute-based access controls.
Restrict unauthorized AWS Region usage.
Validate access through role assumption.
Detect non-compliant IAM policies using AWS Config.
Document security configurations and testing evidence.
🏗️ 3. AWS Architecture

The solution uses the following AWS services:

AWS Service	Purpose
AWS IAM	Role-based permissions and policy enforcement
Amazon S3	Tag-based object access control
Amazon EC2	Read-only infrastructure visibility
Amazon CloudWatch	Monitoring and metrics access
AWS Config	IAM policy compliance evaluation
AWS Lambda	Custom compliance evaluation logic
AWS CloudFormation	Infrastructure provisioning
Architecture Design

Three enterprise IAM roles were configured:

Enterprise Analyst

Read approved analytics reports.
Read/write Analyst-tagged objects.
List S3 buckets.

Enterprise Developer

Read/write Developer-tagged objects.
View EC2 resources.
Access CloudWatch monitoring.
List S3 buckets.

Enterprise Finance

Access AWS Cost Explorer.
No access to S3, EC2, or CloudWatch.

All three roles have a shared regional restrictions policy.

🔒 4. Security Controls Implemented
4.1 Principle of Least Privilege

IAM policies were reviewed and modified to restrict permissions according to business requirements.

Unnecessary permissions were removed, and resource-level restrictions were introduced where applicable.

4.2 Role-Based Access Control (RBAC)

Three IAM roles represent different organizational responsibilities:

Analyst
Developer
Finance

Each role has a dedicated permissions policy and a shared restrictions policy.

4.3 Attribute-Based Access Control (ABAC)

Amazon S3 object tags determine whether specific objects can be accessed.

Example: Analyst access

JSON
"Condition": {
"StringEquals": {
"s3:ExistingObjectTag/Role": "analyst"
}
}

This condition allows object access only when the specified tag matches, assuming the remaining authorization requirements are satisfied.

Example: Analytics report access

JSON
"Condition": {
"StringEquals": {
"s3:ExistingObjectTag/Stage": "ObfuscatedReportReady"
}
}

This restricts Analyst downloads to approved reports.

4.4 Regional Access Restrictions

A shared IAM restrictions policy enforces regional controls.

Permitted AWS Regions:

us-east-1
us-east-2
us-west-1
us-west-2

The policy is designed to deny covered operations outside these approved Regions.

🧪 5. IAM Security Testing

IAM permissions were validated by assuming the respective roles in the AWS Management Console.

Analyst Role
Test	Expected Result
Download approved analytics report	Allowed
Download non-obfuscated report	Denied
Upload Analyst-tagged object	Allowed
Access unrelated AWS services	Denied
Developer Role
Test	Expected Result
View CloudWatch metrics	Allowed
View EC2 security groups	Allowed
Upload Developer-tagged object	Allowed
Download Developer-tagged object	Allowed
Download Analyst-tagged object	Denied
Finance Role
Test	Expected Result
Access AWS Cost Explorer	Allowed
Access S3 objects	Denied
Access EC2 resources	Denied
Access CloudWatch monitoring	Denied

Test screenshots are maintained as implementation evidence.

🛡️ 6. AWS Config Compliance Monitoring

AWS Config was configured to evaluate IAM policies using a custom AWS Lambda function.

The Lambda function checks IAM policy documents for references to restricted AWS resources.

Restricted Resource Configuration
Python
RESTRICTED_RESOURCES = [
"arn:aws:s3:::super-secret-bucket"
]
Compliance Evaluation

The test policy:

bad-policy-that-breaks-enterprise-restrictions

contains permissions referencing the restricted resource.

The Lambda function evaluates the policy and submits a NON_COMPLIANT result to AWS Config when the restricted resource is detected.

Validation Outcome

The test policy was identified under the AWS Config rule:

ConfigRulePolicyEnforcement

This demonstrated the detection of a policy violating the configured resource restriction.

Implementation limitation: The starter Lambda function primarily reports non-compliant findings and does not implement comprehensive compliant-policy evaluation.

🔧 7. Troubleshooting and Problem Solving

Several issues were investigated during implementation.

Issue 1: S3 Bucket Listing Denied

Problem: The Analyst role could not list objects inside the analytics report bucket.

Root cause: Missing s3:ListBucket permission.

Resolution: Added bucket-level listing permissions using the appropriate S3 bucket ARNs.

Issue 2: Analyst Object Upload Denied

Problem: Uploading an object with Role=analyst returned Access Denied.

Root cause: The tagged upload required an additional S3 tagging permission.

Resolution: Added s3:PutObjectTagging alongside the existing conditional s3:PutObject permission.

Outcome: Tagged object upload succeeded.

Issue 3: AWS Config Compliance Results Missing

Problem: AWS Config initially displayed no compliance results for the intentionally non-compliant IAM policy.

Investigation included:

AWS Config recording settings
IAM policy resource discovery
Lambda invocation logs
Configuration-change triggers
IAM policy resource matching

Outcome: The problematic IAM policy subsequently appeared in AWS Config and was listed under the rule's non-compliant resources.

📚 8. Key Security Concepts Demonstrated
AWS IAM policy evaluation
Identity-based permissions
Role-based access control
Attribute-based access control
S3 object tagging
Least-privilege security
IAM explicit deny
AWS Region restrictions
Cloud security monitoring
Automated compliance evaluation
Security troubleshooting
💡 9. Lessons Learned

This project reinforced several important security engineering principles:

Listing and reading are separate permissions. S3 bucket visibility does not automatically grant object access.
IAM resource ARNs must match the requested action. Bucket-level and object-level operations require appropriate resource definitions.
Object tags can enforce granular authorization. Tag conditions support access separation within shared S3 buckets.
Effective permissions require testing. A syntactically valid IAM policy does not guarantee successful authorization.
Compliance monitoring depends on configuration recording. AWS Config must receive relevant resource changes before evaluation can occur.
Security controls require evidence. Functional testing is necessary to demonstrate that policies behave as intended.
🚀 10. Future Enhancements

Potential improvements include:

SNS notifications for non-compliant IAM policies.
More comprehensive Lambda compliance evaluation.
Automated IAM policy testing.
Additional object-tag integrity controls.
Infrastructure-as-Code improvements.
CI/CD security validation.
⚠️ Disclaimer

This project was implemented in a Udacity-provided AWS educational lab environment.

It demonstrates practical IAM security configuration, access validation, and compliance monitoring in a simulated enterprise scenario.

It does not represent a production deployment.
