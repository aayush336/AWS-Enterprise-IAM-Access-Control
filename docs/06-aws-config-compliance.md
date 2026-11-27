# AWS Config & Lambda Compliance Monitoring

**Project:** Enterprise IAM Implementation and Enforcement  
**Author:** Aayush Bhatt  
**Environment:** Udacity AWS Lab  
**AWS Region:** `us-east-1`

---

## 1. Objective

Implement automated IAM policy compliance monitoring using **AWS Config and AWS Lambda**.

The solution identifies IAM policies referencing restricted AWS resources and reports policy violations as `NON_COMPLIANT`.

### AWS Services

- **AWS Config:** Records IAM policy configurations and tracks compliance.
- **AWS Lambda:** Evaluates IAM policy documents against restricted resources.
- **Amazon CloudWatch:** Captures Lambda execution logs.
- **Amazon SNS:** Optional compliance alerting integration.

---

## 2. Compliance Architecture

The implementation follows this workflow:

1. AWS Config records an IAM policy configuration change.
2. The custom Config rule invokes AWS Lambda.
3. Lambda retrieves the IAM policy configuration from the event.
4. Lambda examines the default policy version.
5. The policy's resource ARNs are compared against restricted resources.
6. Matching policies are reported as `NON_COMPLIANT`.

### AWS Config Rule

**Rule Name:** `ConfigRulePolicyEnforcement`

**Lambda Function:** `config-rule-enforcement`

**Monitored Resource Type:** `AWS::IAM::Policy`

**Evaluation Mode:** Detective

**Trigger:** Configuration changes

---

## 3. Lambda Compliance Configuration

The Lambda function contains the following restricted-resource configuration:

```python
RESTRICTED_RESOURCES = [
    "arn:aws:s3:::super-secret-bucket"
]

ALERTING_ENABLED = False
```

The restricted S3 bucket ARN represents a resource that IAM policies must not grant access to.

The bucket does not need to physically exist for the Lambda function to identify its ARN in an IAM policy.

### Compliance Evaluation Logic

The function compares resource ARNs from IAM policy statements against the restricted-resource list.

```python
if any(
    resource in RESTRICTED_RESOURCES
    for resource in statement.get("Resource", [])
):
    client = boto3.client("config")

    client.put_evaluations(
        Evaluations=[
            {
                "ComplianceResourceType": resource_type,
                "ComplianceResourceId": resource_id,
                "ComplianceType": "NON_COMPLIANT",
                "Annotation": "The policy has a restricted resource listed",
                "OrderingTimestamp": datetime.datetime.now()
            }
        ],
        ResultToken=event["resultToken"]
    )
```

**Note:** This is an excerpt from the implemented Lambda function, not the complete source code.

---

## 4. Non-Compliant IAM Policy

An intentionally non-compliant IAM policy was used to validate the detection mechanism.

**Policy Name:**

`bad-policy-that-breaks-enterprise-restrictions`

### Policy Configuration

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AccessToRestrictedResource",
      "Effect": "Allow",
      "Action": [
        "s3:Get*",
        "s3:List*"
      ],
      "Resource": [
        "arn:aws:s3:::super-secret-bucket"
      ]
    }
  ]
}
```

The policy grants S3 permissions referencing a resource explicitly included in the Lambda restricted-resource list.

This creates the intended compliance violation.

---

## 5. Implementation & Troubleshooting

### Issue: Missing AWS Config Evaluation Results

Initially, the AWS Config rule displayed no compliance results for the intentionally non-compliant policy.

### Investigation

The following components were examined:

1. AWS Config configuration recorder status.
2. IAM policy resource recording.
3. AWS Config rule trigger configuration.
4. Lambda function deployment.
5. CloudWatch Lambda execution logs.
6. Restricted-resource ARN matching.

### Findings

- AWS Config recording was enabled.
- `AWS::IAM::Policy` was included in recorded resource types.
- The Lambda restricted-resource configuration matched the bad policy.
- The bad IAM policy initially did not appear in AWS Config's resource inventory.
- The policy subsequently appeared in AWS Config Resources.

### Resolution

After the IAM policy became visible in AWS Config, the rule was re-evaluated.

The policy appeared under the rule's non-compliant resources.

---

## 6. Compliance Validation Results

| Validation Check | Observed Result |
|------------------|-----------------|
| AWS Config recording enabled | PASS |
| IAM Policy resource recording configured | PASS |
| Lambda restricted ARN configured | PASS |
| Bad IAM policy exists | PASS |
| Restricted resource ARN matches | PASS |
| Bad policy recorded by AWS Config | PASS |
| Config rule evaluation completed | PASS |
| Bad policy identified as non-compliant | PASS |

### Final Result

**AWS Config Rule:** `ConfigRulePolicyEnforcement`

**Evaluated Policy:** `bad-policy-that-breaks-enterprise-restrictions`

**Compliance Result:** `NON_COMPLIANT`

This demonstrates successful detection of an IAM policy referencing a restricted AWS resource.

---

## 7. Security Considerations

The implemented Lambda function demonstrates restricted-resource detection but has several limitations:

- Resource matching relies on exact ARN comparisons.
- Wildcard resource patterns are not comprehensively evaluated.
- The function does not explicitly verify the statement's `Effect`.
- Compliant policies are not automatically reported as `COMPLIANT`.
- SNS alerting is disabled.

These limitations provide opportunities for future improvements.

---

## 8. Future Enhancements

Potential enhancements include:

- Enable SNS notifications for non-compliant IAM policies.
- Support wildcard resource matching.
- Validate `Allow` and `Deny` statement effects.
- Submit both `COMPLIANT` and `NON_COMPLIANT` evaluations.
- Improve error handling and execution logging.
- Implement automated compliance testing.

---

## 9. Key Learnings

This implementation strengthened practical understanding of:

- AWS Config custom rules.
- Lambda-based compliance evaluation.
- IAM policy configuration monitoring.
- AWS Config resource recording.
- CloudWatch troubleshooting.
- Automated security policy enforcement.

---

## Conclusion

The AWS Config and Lambda integration successfully demonstrated detection of an intentionally non-compliant IAM policy.

The project highlights how cloud security teams can use automated configuration monitoring to identify policy violations and improve security visibility.

**Environment:** Udacity AWS Educational Lab
