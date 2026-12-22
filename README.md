# AWS Cloud Operations & Incident Response Monitoring

## Project Overview
This project demonstrates an AWS cloud operations monitoring and incident notification setup. It uses AWS services to collect management events, monitor EC2 metrics, and deliver incident notifications.

## AWS Services Used
- Amazon S3 – Stores CloudTrail logs, the incident report, and project evidence.
- AWS CloudTrail – Records AWS account management activity.
- Amazon CloudWatch – Monitors EC2 CPU utilization through an alarm.
- Amazon SNS – Sends email notifications.
- Amazon EventBridge – Matches EC2 instance state-change events and routes them to SNS.
- Amazon EC2 – Used for the server monitoring demonstration.
- AWS CloudShell – Used to prepare the incident report and inspect project information.

## Architecture

EC2 state-change events → EventBridge → SNS → Email

AWS account management events → CloudTrail → S3

EC2 CPU metrics → CloudWatch Alarm → SNS → Email

## Implementation

1. Created a private S3 bucket named `cloud-ops-incident-arpita-2026` in the Mumbai region (`ap-south-1`).
2. Enabled all S3 Block Public Access settings and used default SSE-S3 encryption.
3. Configured CloudTrail management-event logging and stored its log files in S3.
4. Launched an Amazon Linux EC2 instance for a monitoring demonstration and verified its status checks and metrics. The instance was later terminated during cleanup.
5. Created a CloudWatch CPU utilization alarm named `High-CPU-Utilization-Alert`, with an Average statistic, a 5-minute period, and a threshold greater than 70%.
6. Created an SNS topic named `cloud-ops-incident-alerts` and confirmed the email subscription.
7. Verified direct SNS email delivery with a test message.
8. Created an EventBridge rule named `cloud-ops-ec2-stop-detection` to match EC2 instance state-change events where the state is `stopped`, with the SNS topic as its target.
9. Verified EventBridge-to-SNS-to-email delivery using a separate custom test event and temporary test rule.
10. Prepared an incident report and uploaded it, along with project evidence screenshots, to the S3 `incident-reports` folder.

## Incident Investigation

CloudTrail recorded a `StopInstances` management event for the demonstration EC2 instance. The event showed a transition from `running` to `stopping`.

The event was recorded successfully. Its presence alone does not establish that the stop was unauthorized or malicious.

## Test Results

| Test | Result |
|---|---|
| CloudTrail management-event recording | Successful |
| SNS email subscription confirmation | Successful |
| Direct SNS test email | Successful |
| Custom EventBridge-to-SNS email test | Successful |
| Main EC2 stop-detection rule configuration | Successful |
| Actual notification from the main EC2 stop rule | Not verified |
| CloudWatch CPU alarm reaching ALARM state | Not verified |

## Findings and Limitations

- The main EC2 stop-detection rule was configured, but an actual notification from that rule was not verified.
- The CloudWatch alarm later showed `Insufficient data` after EC2 cleanup.
- No automated remediation or recovery action was configured or performed.
- The EC2 instance was terminated during project cleanup.

## Conclusion

This project demonstrates AWS monitoring configuration, CloudTrail event recording, SNS email delivery, and custom EventBridge notification testing. The main EC2 stop-rule notification and CPU alarm triggering remain unverified.

## Evidence

Screenshots and the incident report are stored in the Amazon S3 bucket under:

`incident-reports/`

**AWS Region:** Asia Pacific (Mumbai) – `ap-south-1`
