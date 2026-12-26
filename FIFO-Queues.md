If you have a queue configured as a [FIFO Queue](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-fifo-queues.html), Shoryuken detects it automatically.

## How does that work?

If you send a message using [[perform_async|Sending a message]] or [[ActiveJob|Rails Integration Active Job]], Shoryuken will automatically set the Message Group ID to `ShoryukenMessage` and the Message Deduplication ID to a SHA-256 hash of the message body (for ActiveJob, without `job_id` and `enqueued_at`).

To set your own values, pass `message_group_id` and `message_deduplication_id` to `perform_async` or `send_message`:

```ruby
MyWorker.perform_async(
  'body',
  message_group_id: 'id',
  message_deduplication_id: 'id'
)

Shoryuken::Client.queues('queue.fifo').send_message(
  message_body: 'body', 
  message_group_id: 'id', 
  message_deduplication_id: 'id'
)
```

For ActiveJob, use `.set` (see [[Set SQS SendMessage parameters with .set|Rails Integration Active Job#set-sqs-sendmessage-parameters-with-set]]).

### ActiveJob adapters and group order

To keep the order of jobs in a Message Group ID, enqueue them with the `:shoryuken` adapter. The `:shoryuken_concurrent_send` adapter sends each job asynchronously, so jobs of one group can reach SQS in a different order than they were enqueued. See [[Active Job Queue Adapters|Rails Integration Active Job#active-job-queue-adapters]].

### Turning off automatic deduplication IDs

Two sends of an identical body within the SQS 5-minute deduplication window get the same Message Deduplication ID, so SQS drops the second one. Each setting turns off one generated ID:

```ruby
# Full-body hash: perform_async, Queue#send_message, Queue#send_messages,
# and ActiveJob when the adapter's ID is off
Shoryuken.fifo_message_deduplication = false

# ActiveJob adapter's ID (body without job_id and enqueued_at)
Shoryuken.active_job_fifo_message_deduplication = false
```

Both default to `true`. An explicit `message_deduplication_id` is always used. With `fifo_message_deduplication = false`, give a `message_deduplication_id` yourself or enable `ContentBasedDeduplication` on the queue; for ActiveJob, this is needed only when both settings are `false`. With only `active_job_fifo_message_deduplication = false`, each ActiveJob enqueue still gets a SHA-256 hash of the full message body. The body includes the `job_id`, so distinct enqueues are not deduplicated.

*Note:* If you are fetching from a FIFO queue and not using the batch option for workers, the fetcher will fetch a maximum of one message at a time, in order to ensure that the messages for a particular Message Group ID are executed in FIFO order ([see `fetcher.rb`](https://github.com/ruby-shoryuken/shoryuken/blob/main/lib/shoryuken/fetcher.rb)). It is better to keep `concurrency > 1` in this case, so that your worker can service jobs from other Message Group IDs at the same time.

You might also consider using the [[batch|Worker options#batch]] option to fetch more messages at once, but process them in sequence. SQS will not release the next message for a particular Message Group ID until the currently-received ones are deleted or become visible again. [See the AWS docs](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues-understanding-logic.html) (sections "Receiving messages" and "Additional notes on FIFO behavior") for more info.

A batch can hold messages of several Message Group IDs. If the worker raises an error, `auto_delete` deletes no message of the batch, so every group in the batch stays blocked until the visibility timeout ends. Then SQS delivers all messages of the batch again, also those of the other groups (except the messages it moves to a dead-letter queue, see below). When the error matches the worker's [[non_retryable_exceptions|Worker options#non_retryable_exceptions]], Shoryuken deletes every message of the batch at once instead. For example, when a batch holds messages of groups `a`, `b` and `c` and one `b` message fails, the next messages of group `c` wait until the batch is delivered again. [[retry_intervals|Worker options#retry_intervals]] and [[auto_visibility_timeout|Worker options#auto_visibility_timeout]] do not apply to batch workers.

## Receiving messages

There is no special configuration needed to receive FIFO messages, you only need to configure the queue in the [[same way you would if it was a standard queue|Shoryuken options#queues]].

### Process one by one

Without [[batch|Worker options#batch]], Shoryuken already fetches at most one message per receive from a FIFO queue, so no configuration is needed. With `batch: true`, set `max_number_of_messages: 1` to fetch one message at a time:

```ruby
Shoryuken.sqs_client_receive_message_opts = { 
  max_number_of_messages: 1 
}
```

The example sets the options of the `default` group only; for other groups, set them per group or per queue. See [[Receive Message options]].

### Jobs longer than the visibility timeout

When a job runs longer than the visibility timeout, SQS makes its message visible again while the first run is still busy, and Shoryuken runs it again. The next messages of the same Message Group ID can then run and finish before the first run ends, so the group is no longer processed in order. This is SQS behaviour. To prevent it, enable [[auto_visibility_timeout|Worker options#auto_visibility_timeout]], or set the timeout the message is received with (a `visibility_timeout` in [[sqs_client_receive_message_opts|Receive Message options]], else the queue's `VisibilityTimeout`) above the worst-case run time of the job. `auto_visibility_timeout` does not apply to `batch: true` workers; for ActiveJob jobs, if you start Shoryuken with `-R` (it loads the Rails app), set it through `Shoryuken.default_worker_options` in `config/application.rb` (see [[Default worker options|Worker options#default-worker-options]]). See [[Best Practices|Best Practices#keep-the-visibility-timeout-longer-than-your-longest-job]].

## Failures and dead-letter queues

When a worker raises an error, Shoryuken does not delete the message (see [[Retrying a message]]), unless the error matches the worker's [[non_retryable_exceptions|Worker options#non_retryable_exceptions]]. SQS returns no other message of the same Message Group ID until that message is deleted or becomes visible again ([see the AWS docs](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues-understanding-logic.html)). What happens next depends on the [redrive policy](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html) of the queue:

- **Without a redrive policy**, SQS delivers the failed message again after each visibility timeout. The message group stays blocked until the message succeeds, or until it is older than the [`MessageRetentionPeriod`](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_SetQueueAttributes.html) of the queue. Then SQS deletes the message, and the next message of the group runs.
- **With a redrive policy**, SQS moves the message to the dead-letter queue (DLQ) after `maxReceiveCount` receives. Then the next message of the same group runs, so the group is no longer processed in order. AWS advises not to use a DLQ with a FIFO queue if you need the exact order of messages. The enqueue timestamp resets when SQS moves the message to the DLQ, so it stays there for the DLQ's full `MessageRetentionPeriod`. For standard queues the timestamp does not reset, see [[Retrying a message]].

For example, with `maxReceiveCount: 3`, a `paid` message fails 3 times and SQS moves it to the DLQ. Then the `shipped` message of the same group runs.

When you move the message back from the DLQ later, for example with `shoryuken sqs mv`, it is sent as a new message with the same Message Group ID (see [[Shoryuken SQS CLI]]). It goes to the end of its group: the redriven `paid` message runs after `shipped`.

If the order of a group matters, use one of these patterns:

- Keep the redrive policy, and make the worker check that the previous step is done before it does its work. If it is not done, the worker raises an error, so SQS delivers the message again. This message also moves to the DLQ after `maxReceiveCount` receives.
- Do not set a redrive policy. The group stays blocked until the message succeeds, so alert on the failures and fix the cause before the `MessageRetentionPeriod` ends. Else SQS deletes the message and it is lost.

### Detecting the last receive

In a worker, `sqs_msg.last_receive?` tells you whether this is the last receive before SQS moves the message to the DLQ. It is `true` when the `ApproximateReceiveCount` of the message has reached the `maxReceiveCount` of the queue. If the worker does not delete the message now, the next receive moves it to the DLQ, and the next message of the group runs. This is the point to alert:

```ruby
class OrderWorker
  include Shoryuken::Worker

  shoryuken_options queue: 'orders.fifo', auto_delete: true

  def perform(sqs_msg, body)
    process(body)
  rescue StandardError
    notify_ops(sqs_msg.message_id) if sqs_msg.last_receive?
    raise
  end
end
```

`last_receive?` returns `false` when the queue has no redrive policy or the receive count is unknown. With the [[Shoryuken Inline adapter]] it always returns `false`.

`Shoryuken::Queue#max_receive_count` returns the `maxReceiveCount` of the redrive policy as an Integer, or `nil` when the queue has no redrive policy. Shoryuken reads it once per queue and caches it, so `last_receive?` does not make an SQS call for each message.
