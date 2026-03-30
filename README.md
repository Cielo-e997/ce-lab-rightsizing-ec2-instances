# Lab M7.03 - Rightsizing EC2 Instances

## Overview

In this lab, I launched multiple EC2 instances, installed the CloudWatch agent, generated synthetic load, analyzed CPU and memory utilization, and evaluated rightsizing opportunities based on actual metrics.

Because of account limitations, I adapted the instance sizes to free-tier-compatible options while keeping the same goal of the exercise: compare active versus underutilized instances and verify a resize operation.

---

## What I Did

- Launched 3 EC2 instances for comparison:
  - `rightsizing-web-server` → `t3.small`
  - `rightsizing-api-server` → `t3.micro`
  - `rightsizing-data-processor` → `t3.micro`
- Created and used a `user-data.sh` script to install:
  - `stress`
  - `amazon-cloudwatch-agent`
- Configured the CloudWatch agent to collect:
  - memory utilization
  - disk utilization
- Added the required IAM role and policies for:
  - CloudWatch Agent
  - AWS Systems Manager
- Verified that the CloudWatch agent was running and publishing metrics
- Generated synthetic load on the web-server instance using `stress`
- Collected and reviewed CPU and memory metrics for all three instances
- Attempted to use AWS Compute Optimizer, but the account was not enrolled
- Created a manual rightsizing recommendation based on CloudWatch data
- Resized the `api-server` instance and verified the new instance type successfully

---

## Key Findings

- `rightsizing-web-server` showed very high CPU utilization during the stress test:
  - **Avg CPU:** 97.75%
  - **Avg Memory:** 26.81%
  - Recommendation: **keep current size**
- `rightsizing-api-server` remained mostly idle:
  - **Avg CPU:** 0.49%
  - **Avg Memory:** 21.23%
- `rightsizing-data-processor` also remained mostly idle:
  - **Avg CPU:** 0.49%
  - **Avg Memory:** 21.21%

These results clearly show the difference between an instance under active workload and instances that are underutilized.

---

## Rightsizing Notes

In the original lab, larger instance types such as `t3.large` and `m5.xlarge` were used.  
In this environment, those instance types were not available because of account restrictions, so the lab was adapted using free-tier-compatible instance types.

Because of that limitation:
- the analysis still demonstrates rightsizing logic correctly
- but savings projections were not as dramatic as in the original example

---

## Compute Optimizer

AWS Compute Optimizer was not available in this account during testing.

Returned error:

`OptInRequiredException: Aws account is not registered for recommendation.`

For that reason, the rightsizing analysis was performed manually using CloudWatch CPU and memory metrics.

---

## Final Verification

After resizing, the final running instance types were:

- `rightsizing-web-server` → `t3.small`
- `rightsizing-api-server` → `t3.small`
- `rightsizing-data-processor` → `t3.micro`

This confirmed that the resize operation was completed successfully.

---

## Project Structure

- `README.md`
- `docs/rightsizing-report.md`
- `scripts/user-data.sh`
- `screenshots/cloudwatch-metrics.png`
- `screenshots/post-resize-verification.png`

---

## Screenshots

- `screenshots/cloudwatch-metrics.png`
- `screenshots/post-resize-verification.png`

---

## Conclusion

This lab was a practical introduction to EC2 rightsizing.

It showed how important it is to base instance sizing decisions on real utilization data instead of assumptions. Even in a small lab environment, the difference between active and idle workloads was easy to identify, and the resize workflow was successfully completed end to end.