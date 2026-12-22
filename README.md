# AWS Cloud Operations & Automated Incident Response System

## Project Overview

This project demonstrates an AWS cloud operations monitoring and incident notification system. It focuses on monitoring EC2 instance activity, collecting AWS management events, configuring CPU alarms, and delivering incident notifications through email.

The project uses AWS monitoring, logging, and notification services to demonstrate how cloud administrators can observe infrastructure activity and investigate operational events.

## Project Architecture

![AWS Cloud Operations Architecture](AWS%20Cloud%20Operations%20Architecture.png)

### Architecture Flows

**1. EC2 Incident Detection**

EC2 Instance → Amazon EventBridge → Amazon SNS → Email Notification

**2. CPU Monitoring**

Amazon CloudWatch → CPU Alarm → Amazon SNS → Email Notification

**3. Audit and Logging**

AWS CloudTrail → Amazon S3

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon EC2 | Demonstrated server monitoring and instance state changes |
| Amazon S3 | Stored CloudTrail logs and incident evidence |
| AWS CloudTrail | Recorded AWS management events and API activity |
| Amazon CloudWatch | Monitored EC2 CPU utilization and configured an alarm |
| Amazon SNS | Delivered email notifications |
| Amazon EventBridge | Detected EC2 stopped-state events and routed notifications |
| AWS CloudShell | Created and uploaded the incident report |

## Implementation Details

### 1. Amazon S3 Configuration

- Created a private S3 bucket named `cloud-ops-incident-arpita-2026`.
- Selected the Mumbai AWS Region (`ap-south-1`).
- Enabled all four Block Public Access settings.
- Used default SSE-S3 encryption.
- Stored CloudTrail logs and incident report evidence in the bucket.

### 2. AWS CloudTrail Configuration

- Created a management event trail named `cloud-ops-monitoring-trail`.
- Configured the S3 bucket as the log destination.
- Enabled log file validation.
- Selected management events.
- Verified recorded AWS management events, including EC2 instance operations.

CloudTrail Event History was used to investigate the EC2 `StopInstances` event.

### 3. Amazon EC2 Monitoring Demonstration

- Created an EC2 instance named `cloud-ops-monitoring-server`.
- Used Amazon Linux 2023.
- Demonstrated instance monitoring and CPU metric collection.
- Verified the instance status checks.
- Later terminated the instance during project cleanup.

No additional EC2 instance was retained after the demonstration.

### 4. Amazon CloudWatch Alarm

Configured an alarm named `High-CPU-Utilization-Alert`.

**Alarm configuration:**

- Metric: CPUUtilization
- Statistic: Average
- Period: 5 minutes
- Threshold: Greater than 70%
- Datapoints to alarm: 1 out of 1
- Missing data treatment: Treat as missing
- Notification action: Amazon SNS topic `cloud-ops-incident-alerts`

The alarm was configured successfully. A real CPU threshold breach and transition to the ALARM state were not tested.

### 5. Amazon SNS Email Notifications

- Created an SNS Standard topic named `cloud-ops-incident-alerts`.
- Added an email subscription.
- Confirmed the email subscription.
- Published a manual test message.
- Verified that the test notification arrived in the email inbox.

### 6. Amazon EventBridge Configuration

Created an enabled EventBridge rule named `cloud-ops-ec2-stop-detection`.

**Event configuration:**

- Event bus: Default
- Event source: `aws.ec2`
- Detail type: `EC2 Instance State-change Notification`
- Instance state: `stopped`
- Target: SNS topic `cloud-ops-incident-alerts`

A separate temporary custom EventBridge test rule was also configured to test the notification path.

A custom test event was sent successfully, and its notification was received through SNS email delivery.

The actual EC2 stopped-state event notification from the main rule was not verified.

### 7. Incident Report and Evidence

- Created `incident-report.txt` using AWS CloudShell.
- Uploaded the report to the S3 bucket under `incident-reports/`.
- Uploaded project evidence screenshots to the S3 bucket.
- Created this Markdown incident report for GitHub documentation.
- Added project screenshots and the architecture image to this repository.

## Testing and Verification Results

| Test | Result |
|---|---|
| CloudTrail management event recording | Successful |
| EC2 StopInstances event investigation | Successful |
| SNS email subscription confirmation | Successful |
| Manual SNS email notification | Successful |
| Custom EventBridge-to-SNS email test | Successful |
| Main EC2 stopped-state rule configuration | Successful |
| Actual notification from main EC2 rule | Not verified |
| CloudWatch CPU alarm configuration | Successful |
| Actual CPU alarm trigger | Not verified |

## Incident Investigation

CloudTrail Event History recorded an EC2 `StopInstances` event.

**Observed details:**

- Event: `StopInstances`
- AWS Region: `ap-south-1`
- Instance ID: `i-0314bcf67fae4fedd`
- Previous state: Running
- Recorded new state: Stopping
- Event source: `ec2.amazonaws.com`

The event showed an assumed role identity. The available event details did not conclusively establish the individual responsible or the reason for the operation.

The event was investigated through CloudTrail. No claim of malicious activity was made.

## Limitations

- The main EC2 stopped-state EventBridge rule was configured, but its actual notification delivery was not verified using a matching EC2 event after rule creation.
- The CloudWatch CPU alarm was configured, but a real CPU threshold breach was not tested.
- The alarm later showed Insufficient data after the EC2 instance was terminated.
- No automated remediation or instance recovery was implemented.
- The custom EventBridge test verified the EventBridge-to-SNS-to-email delivery path, not the complete main EC2 incident detection path.

## Conclusion

This project provided practical experience with AWS cloud operations, infrastructure monitoring, audit logging, event detection, and email notification configuration.

It demonstrated how CloudTrail, CloudWatch, EventBridge, SNS, EC2, and S3 can work together to support cloud monitoring and incident investigation.

The project also provided hands-on experience investigating AWS management events, configuring monitoring alerts, testing notification delivery, and documenting operational findings.

## Repository Contents

- `README.md` – Project overview and implementation documentation.
- `incident-report.md` – Incident investigation and findings.
- `AWS Cloud Operations Architecture.png` – Project architecture diagram.
- `Screenshot*.png` – AWS configuration and testing evidence.
