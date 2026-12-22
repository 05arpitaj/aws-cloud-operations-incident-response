# AWS Cloud Operations & Incident Response – Incident Report

## 1. Project Overview
This project demonstrates AWS cloud monitoring, account activity logging, and incident notification using AWS services.

## 2. AWS Services Used
- **Amazon S3:** Stores CloudTrail logs and project evidence.
- **AWS CloudTrail:** Records AWS account management events.
- **Amazon CloudWatch:** Monitors EC2 CPU utilization through an alarm.
- **Amazon SNS:** Delivers email notifications.
- **Amazon EventBridge:** Detects EC2 instance state-change events and routes matching events to SNS.
- **Amazon EC2:** Used for the server monitoring demonstration.
- **AWS CloudShell:** Used to prepare this incident report.

## 3. Incident Observed
CloudTrail Event History recorded a `StopInstances` management event for the EC2 monitoring instance.

The event record showed the instance transitioning from **running** to **stopping**.

## 4. Monitoring and Alert Configuration
- CloudWatch alarm: `High-CPU-Utilization-Alert`
- Metric: `CPUUtilization`
- Statistic: Average
- Evaluation period: 5 minutes
- Threshold: Greater than 70%
- Datapoints: 1 out of 1
- Alarm notification action: SNS topic `cloud-ops-incident-alerts`

## 5. Notification Testing
- SNS manual test email: Successful.
- Custom EventBridge-to-SNS-to-email test: Successful.
- Main EC2 stop-detection rule was configured with the stopped-state filter and SNS target.
- Actual notification delivery from the main EC2 stop-detection rule was not verified.

## 6. EventBridge Configuration
- Rule: `cloud-ops-ec2-stop-detection`
- Event source: `aws.ec2`
- Detail type: EC2 Instance State-change Notification
- Configured state: `stopped`
- Target: `cloud-ops-incident-alerts`

## 7. Findings and Limitations
- CloudTrail successfully recorded the StopInstances management event.
- The event showed the instance transitioning from running to stopping.
- The event identity showed an assumed role; the record alone does not establish malicious or unauthorized activity.
- The main EC2 stop-detection rule was configured, but an actual notification from this rule was not verified.
- The CloudWatch alarm later showed Insufficient data after EC2 cleanup.
- No automated remediation was configured or performed.
- The EC2 instance was subsequently terminated during project cleanup.

## 8. Conclusion
The project demonstrates AWS monitoring configuration, CloudTrail event recording, SNS email delivery, and a tested custom EventBridge notification path.

The main EC2 stop rule's real-event notification and CPU alarm triggering remain unverified. This project is a monitoring and notification demonstration, not a fully automated remediation system.
