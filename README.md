# AWS Lab Reference

[AWS_Labs_Reference_Lambda_Updated.docx](AWS_Labs_Reference_Lambda_Updated.docx) is a screenshot guide for AWS hands-on learners. It explains what each console or CloudShell capture demonstrates and maps the figure to the related exercise and step.

## What the guide covers

The guide includes 51 figures across these topics:

- **EC2, IAM, and RDS:** instance launch and inspection, identity and permission review, database availability, and post-lab shutdown.
- **S3 foundations:** Region checks, sample object uploads, and object version history.
- **NetPulse Lambda foundations:** alert-function setup, online-to-offline alert behavior, duplicate suppression, CloudWatch logs, and a scheduled health-sweeper exercise.
- **Lambda fundamentals:** handler inputs and context, environment variables, execution-environment reuse, validation and failure scenarios, CLI invocation, and CloudWatch Logs.

## How to use it

1. Follow the steps and required settings in the relevant exercise workbook.
2. Find the matching figure in the reference guide.
3. Use its caption to understand the screenshot and compare the captured result with your own AWS account.

Screenshots are examples from a particular training account. Names, Regions, instance types, identities, and resource states can differ from your lab. The guide calls out visible differences where they affect interpretation. For example, the final EC2 screenshot shows an intentional stop after the lab to limit compute charges; earlier figures cover launch and verification.

The S3 screenshots show CLI activity and object versions, but do not document every bucket setting. Check the workbook and your S3 console for Block Public Access, versioning, and encryption. Similarly, manual Lambda invocations and CloudWatch metrics do not by themselves confirm an EventBridge schedule is configured and enabled.

## Referenced exercise workbooks

The guide maps its screenshots to these workbooks:

- `AWS_HandsOn_EC2_IAM_RDS_Exercises.docx`
- `AWS_NetPulse_Foundation_Lambda_S3_Exercises.docx`
- `AWS_Lambda_Foundation_Exercises.docx`

Use these workbooks as the source for lab procedures, prerequisites, exact inputs, and expected settings. The reference guide supports those instructions with screenshot explanations.
