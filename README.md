# AI-Powered DevOps Incident Analyzer

Event-driven incident detection and AI-assisted root cause investigation using Amazon Bedrock, AWS Lambda and Systems Manager.

**Designed and implemented by Amjad A.R. | AWS Solutions Architect**

![Architecture](architecture/architecture.png)

## Overview
A controlled CPU spike on an Amazon Linux 2023 EC2 instance running Nginx triggers a CloudWatch alarm. EventBridge invokes Lambda, which collects a live OS snapshot via a restricted SSM command document and retrieves the preceding 15 minutes of CloudWatch telemetry. Amazon Nova Lite analyzes the evidence through the Bedrock Converse API. Lambda publishes the resulting report to SNS for email delivery. Engineers retain remediation authority.

## Demonstration results
| Metric | Observed result |
|---|---|
| Peak CPU | 100% |
| Alarm threshold | >80%, 2 consecutive one-minute datapoints |
| Probable cause | stress-ng-cpu |
| CPU usage by two workers | 99.2% and 98.9% |
| AI-assigned confidence | High |
| Lambda duration | ~6.8 seconds |
| Invocations / errors | 1 / 0 |
| Recovered CPU | 1.36% |
| Email delivery | Successful |

Results from the December 16, 2026 controlled demonstration, not production benchmarks.

![Dashboard during incident](screenshots/dashboard-incident.png)
![Dashboard after recovery](screenshots/dashboard-recovery.png)

[Sanitized incident report](sample-reports/high-cpu-incident.md)

## Repository contents
- `lambda/`: portable Python handler and example environment variables.
- `ssm/`: fixed read-only command document.
- `iam/`: permission templates.
- `eventbridge/`: event filter.
- `cloudwatch/`: agent and dashboard configurations.
- `architecture/`: approved diagram image.
- `screenshots/` and `sample-reports/`: demonstration evidence.

## Deployment (manual POC)
Use an approved isolated test environment. The examples target us-east-1; replace region, account and resource placeholders as needed. Do not use customer or production logs. Confirm model availability and the direct inference model ID in your region.

1. Launch an Amazon Linux 2023 test EC2 instance (the original was t3.micro with 10 GiB root storage). Enable EC2 detailed monitoring for one-minute CPU metrics. Restrict SSH access to your authorized source; permit required outbound HTTPS for AWS APIs. Attach an EC2 instance profile with `CloudWatchAgentServerPolicy` and `AmazonSSMManagedInstanceCore` (EC2 trust principal). Install Nginx and the CloudWatch agent with `sudo dnf install -y nginx amazon-cloudwatch-agent`; enable Nginx with `sudo systemctl enable --now nginx`. Check `curl -I http://localhost`. Confirm SSM Agent is online; start/restart it if needed.
2. Copy `cloudwatch/agent-config.json` to the test instance as `/tmp/poc-agent.json`. Apply using `sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -c file:/tmp/poc-agent.json -s`. Verify CWAgent metrics, actual disk dimensions and both Nginx log groups. Make test HTTP requests. Ensure log streams exist (the error log may require a benign test error).
3. Create a CloudWatch alarm `POC-EC2-HighCPU`: AWS/EC2 CPUUtilization for this instance, Average, period 60 seconds, static threshold greater than 80, 2 of 2 datapoints, missing data not breaching. No alarm action required.
4. Create a Standard SNS topic `POC-AI-Incident-Reports` and confirm a subscription to an approved email address. Create the SSM Command document `POC-Linux-Incident-Diagnostics` using the supplied JSON and target type `/AWS::EC2::Instance`. Test manually on only the POC instance. Keep document version 1, or adjust the Lambda version pin after review.
5. Create Python 3 Lambda `POC-AI-Incident-Analyzer`, handler `lambda_function.lambda_handler`, 256 MB memory, 180-second timeout, no VPC attachment needed for this design. Attach `AWSLambdaBasicExecutionRole` and the supplied IAM template with placeholders replaced. Lambda role trust principal: `lambda.amazonaws.com`. Set environment variables using the example (do not upload actual values to GitHub). Deploy the Python code. Manually invoke with `{}` and check SSM success, telemetry and email.
6. Create an enabled EventBridge rule `POC-HighCPU-Incident-Trigger` on the default bus, using `eventbridge/event-pattern.json`. Target the Lambda with matched event input. Configure console-recommended invocation permissions (execution role with `events.amazonaws.com` trust and the supplied invoke policy, or a correctly scoped Lambda resource-based permission). Verify target permissions. Do not configure unrelated account-wide automation.
7. Create the dashboard from `cloudwatch/dashboard.json` after replacing placeholders and confirming filesystem dimensions. Save the dashboard. The gauges are utilization percentages; Lambda duration is in milliseconds, which the console may format as seconds.
8. On the isolated instance only, install `stress-ng` (`sudo dnf install -y stress-ng`), ensure alarm is OK, then run `stress-ng --cpu 0 --cpu-load 100 --timeout 300s --metrics-brief`. Stop early with Ctrl+C if necessary. Observe alarm, automatic Lambda invocation, report email and recovery. Do not manually invoke Lambda during the event test. A short stress test may not trigger if metrics are delayed or burst credits are exhausted.

## Security and limitations
- This is a POC, not a production-ready incident response system. No automatic remediation is implemented.
- SSM uses a fixed, version-pinned command document; the Lambda role cannot request arbitrary shell commands through this template. Restrict document editing permissions separately.
- CloudWatch metric retrieval and SSM invocation-output retrieval use wildcard resources where required; region restrictions reduce scope but do not isolate all reads to the POC.
- Log samples are limited to one page; process diagnostics are a live snapshot and may miss transient incidents. The `ps` CPU column is a lifetime average; the original `top` tail output is not guaranteed to show the highest consumers.
- Raw log samples may contain sensitive data. Prompt instructions are not a data-loss prevention control. Use synthetic/test data only; review outputs, permissions and organizational policies before sharing. The handler returns telemetry and diagnostic output; avoid exposing the function publicly.
- Duplicate-event protection, robust retries/DLQ, full pagination, recovery notifications, cost controls, prompt-injection defenses and IaC are future improvements. AI confidence is not calibrated and advice requires human review.
- The public-source version is reconstructed from the conversation and includes environment-variable portability, a separate system prompt and minor error-handling changes. It is not the byte-for-byte deployed Lambda code. Local syntax and JSON checks do not establish AWS runtime compatibility; redeploy and test before reuse.

## Cost and cleanup
After collecting evidence, disable the EventBridge rule, stop or terminate only the dedicated POC instance (after preserving required files), and remove POC-only dashboard, alarm, log groups, Lambda, SNS subscriptions/topic, SSM document, EventBridge rule, unused IAM roles/policies, EBS volumes and any dedicated networking resources. Check billing for remaining storage, monitoring and public IPv4 charges. Do not delete shared resources. Terraform is deferred to a future version.

## Publication
Review all files and screenshots and obtain any required employer approval before making the repository public. The editable original draw.io file is not included in this package; add the approved original separately. No license selected pending publication approval.
