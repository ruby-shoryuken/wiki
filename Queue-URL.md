The preferred way to configure queues in Shoryuken is by name. Shoryuken also accepts queue URLs and ARNs, for example `arn:aws:sqs:us-east-1:account-id:queue-name`:

### Via shoryuken.yml

```yaml
concurrency: 25
delay: 10
queues:
  - ['https://sqs.us-east-1.amazonaws.com/account-id/queue-name', 1]
```

### Via CLI

```shell
shoryuken -r ./workers.rb -q https://sqs.us-east-1.amazonaws.com/account-id/queue-name
```

### Worker

```ruby
class Worker
  include Shoryuken::Worker

  shoryuken_options queue: 'https://sqs.us-east-1.amazonaws.com/account-id/queue-name'

  def perform(sqs, body)
    # ...
  end
end
```

Queue URLs and ARNs let you consume messages from multiple regions (and accounts).

For an ARN, Shoryuken builds the queue URL from the region, account ID and queue name in the ARN, with the AWS SQS endpoint of that region. ARNs of the China regions (`arn:aws-cn:sqs:cn-north-1:...`) and the isolated AWS regions work too.

All the queues one process consumes share one SQS client, so they share one set of AWS credentials: Shoryuken uses one SQS client per process, not one per queue or per worker. To consume queues that live in more than one AWS account, use one of these two options:

- **One principal for every queue.** Use a single IAM role or user that can access each account's queues. Cross-account access needs both an IAM policy on the principal and an access policy on each queue in the account that owns it; an IAM policy alone is not enough. See [[Amazon SQS IAM Policy for Shoryuken]] for the SQS actions and [Overview of managing access in Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-overview-of-managing-access.html) for the cross-account policies. A queue in another account must be given by its URL or ARN, not its name: the name lookup does not send the owning account ID.
- **One process per account.** Run a separate Shoryuken process for each account. Give each process its own `-C` configuration file that lists only that account's queues, and its own credentials; see [[Configure the AWS Client]]. If your app sets `Shoryuken.sqs_client` in code with fixed credentials, every process uses those credentials; the `aws` section of a `-C` file applies only when the client is not set in code.
