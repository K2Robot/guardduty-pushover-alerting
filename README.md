# GuardDuty → Pushover alerting

A CloudFormation template that sends Amazon GuardDuty **High** and **Critical** findings to [Pushover](https://pushover.net/) as batched push notifications.

```
GuardDuty ─► EventBridge rule (severity >= 7) ─► SQS queue ─► Lambda ─► Pushover
                                                     │
                                                     └─► DLQ (failed deliveries)
```

- Findings are buffered in SQS and summarised per batch (count of High/Critical findings and affected account IDs), so a burst of findings produces one notification instead of hundreds.
- An SSM parameter acts as a **mute switch**.
- The Pushover token and user keys are stored as **SSM SecureString** parameters and read by the Lambda at runtime. They are never passed as CloudFormation parameters or Lambda environment variables.
- The stack does **not** create or modify GuardDuty itself.

## Prerequisites

1. GuardDuty enabled, with a **delegated administrator account** if you use AWS Organizations. Deploy this stack in that account (and in each Region where you want alerts), so findings from all member accounts are covered.
2. A Pushover account, an **application API token**, and one or more **user keys** (or a group key).
3. Create the two SecureString parameters in the same account and Region before deploying:

   ```bash
   aws ssm put-parameter --name /guardduty/pushover/app-token \
     --type SecureString --value '<your-pushover-app-token>'

   aws ssm put-parameter --name /guardduty/pushover/users \
     --type SecureString --value '<user-key-1>,<user-key-2>'
   ```

   To encrypt them with a customer-managed KMS key, add `--key-id <key-arn>` and pass the same ARN as `SecretsKmsKeyArn` when deploying.

   > Tip: run these commands from a shell with history disabled, or use the console, so secrets don't end up in your shell history.

## Deploy

```bash
aws cloudformation deploy \
  --template-file guardduty-pushover-alerting-template.yaml \
  --stack-name guardduty-pushover \
  --capabilities CAPABILITY_IAM
```

### Parameters

| Parameter | Default | Description |
|---|---|---|
| `MinimumSeverity` | `7` | Minimum GuardDuty severity to alert on (7 = High, 9 = Critical). |
| `PushoverAppTokenParameterName` | `/guardduty/pushover/app-token` | SSM SecureString holding the Pushover app token. |
| `PushoverUsersParameterName` | `/guardduty/pushover/users` | SSM SecureString holding comma-separated user keys or a group key. |
| `SecretsKmsKeyArn` | *(empty)* | Customer-managed KMS key for the SecureStrings. Leave empty for the default `aws/ssm` key. |
| `CriticalEmergencyPriority` | `false` | If `true`, batches containing Critical findings use Pushover emergency priority (repeats until acknowledged). |
| `AlertFooterText` | `Check GuardDuty in the delegated administrator account.` | Text shown at the bottom of each notification. |
| `PushoverEnabledParameterName` | `/guardduty/pushover/enabled` | SSM parameter used as the mute switch (created by the stack). |
| `QueueBatchSize` | `1000` | Maximum SQS messages per Lambda invocation. |
| `MaximumBatchingWindowSeconds` | `300` | How long Lambda waits to fill a batch. Must be at least 1 when `QueueBatchSize` > 10. |
| `LambdaMaximumConcurrency` | `2` | Maximum concurrent Lambda executions. |

## Mute / unmute notifications

```bash
# Mute (findings are consumed and discarded while muted)
aws ssm put-parameter --name /guardduty/pushover/enabled --value false --overwrite

# Unmute
aws ssm put-parameter --name /guardduty/pushover/enabled --value true --overwrite
```

## Rotating Pushover credentials

Update the SecureString value with `aws ssm put-parameter --overwrite`. The Lambda caches the values for up to 5 minutes, so the new value takes effect within that window. No redeploy is needed.

## Testing

Generate sample findings in the GuardDuty console (**Settings → Generate sample findings**) or with:

```bash
aws guardduty create-sample-findings --detector-id <detector-id>
```

Sample findings include High and Critical severities. Expect a notification once the batching window (default 5 minutes) elapses.

## Troubleshooting

- **No notification:** check the Lambda's CloudWatch log group `/aws/lambda/<stack-name>-function`. Look for `notifications-muted` or errors such as `SSM parameters not found`.
- **Messages in the DLQ:** they failed processing 5 times. Inspect the Lambda logs, fix the cause, then redrive the DLQ from the SQS console.

## Cost

At typical finding volumes the cost is negligible: a handful of Lambda invocations and SQS requests per day, plus standard SSM parameter and CloudWatch Logs pricing. Pushover's own pricing applies separately.
