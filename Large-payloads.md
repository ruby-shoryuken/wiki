Amazon SQS accepts a message of at most 1 MiB. A payload that does not fit can wait in S3: store the payload in an S3 object and send a small pointer as the message body. In Shoryuken this is a pair of middleware: a client middleware stores the body when the process sends the message, a server middleware loads it back before the worker runs. An S3 lifecycle rule removes the objects later.

## The limit

An SQS message is at most 1,048,576 bytes (1 MiB) ([Quotas related to messages](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html)). The queue's `MaximumMessageSize` attribute can set a lower limit, from 1 KiB to 1 MiB (default 1 MiB) ([SetQueueAttributes](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_SetQueueAttributes.html)). SQS counts the body and the message attribute names, types and values ([Message metadata for Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-message-metadata.html)).

The example below needs the `aws-sdk-s3` gem.

## Sending: store the body in S3

Client middleware gets the SendMessage parameters with `message_body` already a String; changing the Hash in place changes what is sent. Register it as [Client middleware](Middleware#client-middleware) explains, so that every process that sends messages loads it.

```ruby
class OffloadToS3
  BUCKET = 'large-payloads'
  THRESHOLD = 256 * 1024 # bytes; keep it under the queue's MaximumMessageSize

  def initialize(s3)
    @s3 = s3
  end

  def call(options)
    body = options[:message_body]

    if body.bytesize > THRESHOLD
      key = "shoryuken/#{SecureRandom.uuid}"
      @s3.put_object(bucket: BUCKET, key: key, body: body)
      options[:message_body] = JSON.dump('shoryuken_s3_key' => key)
    end

    yield
  end
end

s3 = Aws::S3::Client.new

Shoryuken.client_middleware do |chain|
  chain.add OffloadToS3, s3
end
```

On a FIFO queue, when Shoryuken generates the `message_deduplication_id` (no explicit ID), it hashes the original body, before the client middleware runs: dedup works on the payload, not on the pointer. A plain send gets that ID while `fifo_message_deduplication` is on (the default). For ActiveJob, while `active_job_fifo_message_deduplication` is on (the default), the adapter generates the ID and its hash leaves out `job_id` and `enqueued_at`; with only that setting `false`, `Queue` hashes the full body including the `job_id`, so distinct enqueues of the same job are not deduplicated. When no ID is generated (`fifo_message_deduplication` `false` for a plain send, both settings `false` for ActiveJob) and the queue has `ContentBasedDeduplication`, SQS hashes the pointer instead: its UUID is new for each send, so identical payloads are not deduplicated. See [[FIFO Queues]].

Batch sends (`Shoryuken::Queue#send_messages`, ActiveJob `perform_all_later`) run the client middleware for each entry.

## Receiving: load the payload back

Shoryuken parses the body once and passes the same object to the middleware chain and to `perform`. The middleware must change that object in place, for example with `Hash#replace`; assigning a new object to the `body` argument changes nothing for the worker.

```ruby
class LoadInPlace
  BUCKET = 'large-payloads'

  def initialize(s3)
    @s3 = s3
  end

  def call(worker, queue, sqs_msg, body)
    if body.is_a?(Array) # a batch worker gets one parsed body per message
      body.map! { |b| payload(b) }
    else
      body.replace(payload(body)) if pointer?(body)
    end

    yield
  end

  private

  def pointer?(body)
    body.is_a?(Hash) && body.key?('shoryuken_s3_key')
  end

  def payload(body)
    return body unless pointer?(body)

    JSON.parse(@s3.get_object(bucket: BUCKET, key: body['shoryuken_s3_key']).body.read)
  end
end

s3 = Aws::S3::Client.new

Shoryuken.configure_server do |config|
  config.server_middleware do |chain|
    chain.add LoadInPlace, s3
  end
end
```

Both middleware are global: `OffloadToS3` runs for every send and `LoadInPlace` for every receive. `LoadInPlace` leaves a body without a pointer alone, so workers that do not use the recipe keep working as before. A worker that receives pointers must use `body_parser: :json`: a `:text` worker gets the pointer JSON as a String in place of its payload, with no error, and `auto_delete` then deletes the message. `replace` needs the same type as the parsed body: `Hash#replace` takes a Hash, so a payload that parses to an Array cannot replace a JSON-object pointer. For a [[batch|Worker options#batch]] worker `body` is an Array of the parsed bodies; `map!` swaps each pointer for its payload in place.

A worker sees nothing special:

```ruby
class ReportWorker
  include Shoryuken::Worker

  shoryuken_options queue: 'reports', auto_delete: true, body_parser: :json

  def perform(sqs_msg, report)
    # report is the payload loaded from S3
  end
end
```

## Active Job

The worker that runs ActiveJob jobs, `Shoryuken::ActiveJob::JobWrapper`, fixes `body_parser: :json`. A `body_parser` that loads from S3 therefore never applies to jobs: the job gets the pointer and fails with `NoMethodError` on every receive, because Active Job looks up the missing `job_class` on `nil` with `constantize` (Rails 8.0) or `safe_constantize` (Rails 8.1); the message comes back until the queue's redrive policy moves it to the dead-letter queue or its retention period ends. The server middleware above works for plain workers and for jobs: `JobWrapper` parses the pointer with `:json`, the middleware replaces it with the job data, and the job runs with its real arguments.

## Error handling

Load the payload in the server middleware, not in a `body_parser`:

- An error in a `body_parser` runs before the server middleware, so [non_retryable_exceptions](Worker-options#non_retryable_exceptions) and `retry_intervals` do not apply to it (see [body_parser](Worker-options#body_parser)). A missing S3 object then fails every receive: the message comes back until the queue's redrive policy moves it to the dead-letter queue or its retention period ends.
- A middleware added with `chain.add` runs inside `NonRetryableException`, so `non_retryable_exceptions` covers its errors. With `non_retryable_exceptions: [Aws::S3::Errors::NoSuchKey]`, a missing object deletes the message on the first receive. For ActiveJob jobs the option belongs to `JobWrapper`: set it through `Shoryuken.default_worker_options` (see [Default worker options](Worker-options#default-worker-options)). S3 reports `NoSuchKey` only when the caller also has `s3:ListBucket` on the bucket; without it the read fails with `AccessDenied` ([GetObject](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetObject.html)) and the message is retried like any other error. For a [[batch|Worker options#batch]] worker, one missing object deletes every message of the batch.

## Cleanup

Let an S3 [lifecycle rule](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) expire the objects. Do not delete the object after the job: `AutoDelete` ignores the result of `delete_messages`, and `delete_messages` only logs a batch entry it could not delete, so a message whose delete failed comes back and its payload can already be gone.

The objects must outlive every message that can still point at them. SQS keeps a message for the queue's `MessageRetentionPeriod`: 4 days by default, 14 days at most. On a standard queue the message keeps its original enqueue timestamp when SQS moves it to a dead-letter queue, so the object must outlive the longer of the two queues' retention periods; on a FIFO queue the timestamp resets there, so a message can live for the two retention periods added together ([message retention periods](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html#understanding-message-retention-periods)). Set the lifecycle expiration longer than that. A message you send back from a dead-letter queue (`shoryuken sqs mv` or `shoryuken sqs requeue`, see [[Shoryuken SQS CLI]]) is a new send and its retention period starts again, but it still points at the same object, whose age does not restart: the expiration must also cover the time until you redrive.
