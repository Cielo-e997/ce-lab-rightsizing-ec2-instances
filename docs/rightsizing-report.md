# EC2 Rightsizing Report

## Analysis Period
- **Date:** March 30, 2026
- **Duration:** 30 minutes of monitoring
- **Method:** CloudWatch metrics and synthetic load testing

## Instance Analysis

| Instance Name | Current Type | Avg CPU % | Avg Mem % | Recommended Type | Notes |
|---------------|-------------|-----------|-----------|------------------|-------|
| rightsizing-web-server | t3.small | 97.75% | 26.81% | t3.small (keep) | Instance handled the synthetic load and should remain at its current size |
| rightsizing-api-server | t3.micro | 0.49% | 21.23% | t3.micro (keep) | Underutilized, but already running on a small free-tier-compatible size |
| rightsizing-data-processor | t3.micro | 0.49% | 21.21% | t3.micro (keep) | Underutilized, but already running on a small free-tier-compatible size |

## Key Findings

1. The web-server instance experienced sustained high CPU utilization during the synthetic stress test, confirming that it is actively handling workload and should not be downsized.
2. The api-server and data-processor instances remained nearly idle during the observation window, showing clear signs of over-provisioning relative to actual usage.
3. Because this lab was adapted to account limitations, the idle instances were already launched on small free-tier-compatible instance types, so no further downsizing was applied.

## Compute Optimizer

AWS Compute Optimizer was not available in this account at the time of testing.

Error returned:
`OptInRequiredException: Aws account is not registered for recommendation.`

As a result, rightsizing recommendations were made manually based on CloudWatch CPU and memory metrics.

## Recommendations

1. **rightsizing-web-server:** Keep current size (`t3.small`) because CPU utilization reached nearly 98% under load.
2. **rightsizing-api-server:** Keep current size (`t3.micro`) for this lab setup. In a larger production environment, this workload would be a candidate for downsizing.
3. **rightsizing-data-processor:** Keep current size (`t3.micro`) for this lab setup. Utilization was low, but the instance is already running on a minimal size appropriate for this account.

## Screenshots

- `screenshots/cloudwatch-metrics.png`
- `screenshots/post-resize-verification.png`