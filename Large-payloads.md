Amazon SQS accepts a message of at most 1 MiB. A payload that does not fit can wait in S3: store the payload in an S3 object and send a small pointer as the message body. In Shoryuken this is a pair of middleware: a client middleware stores the body when the process sends the message, a server middleware loads it back before the worker runs. An S3 lifecycle rule removes the objects later.

## The limit

An SQS message is at most 1,048,576 bytes (1 MiB). The queue's `MaximumMessageSize` attribute can set a lower limit, from 1 KiB to 1 MiB (default 1 MiB). SQS counts the body and the message attribute names, types and values ([Quotas related to messages](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html), [SetQueueAttributes](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_SetQueueAttributes.html)).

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

On a FIFO queue Shoryuken generates the `message_deduplication_id` from the original body, before the client middleware runs: SQS deduplicates on the payload, not on the pointer.

Batch sends (`Shoryuken::Queue#send_messages`, ActiveJob `perform_all_later`) run the client middleware for each entry from 8.0. On 7.0.4 and earlier they skip it: the offload does not run for them, and a batch over 1 MiB fails with `BatchRequestTooLong`.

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
      body.replace(payload(body))
    end

    yield
  end

  private

  def payload(body)
    return body unless body.is_a?(Hash) && (key = body['shoryuken_s3_key'])

    JSON.parse(@s3.get_object(bucket: BUCKET, key: key).body.read)
  end
end

s3 = Aws::S3::Client.new

Shoryuken.configure_server do |config|
  config.server_middleware do |chain|
    chain.add LoadInPlace, s3
  end
end
```

The example detects a JSON-object pointer, so the workers need `body_parser: :json`. `replace` needs the same type as the parsed body: `Hash#replace` takes a Hash, so a payload that parses to an Array cannot replace a JSON-object pointer; with `body_parser: :text` the body is a String and `String#replace` takes a String. For a [[batch|Worker options#batch]] worker `body` is an Array of the parsed bodies; `map!` swaps each pointer for its payload in place.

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

The worker that runs ActiveJob jobs, `Shoryuken::ActiveJob::JobWrapper`, fixes `body_parser: :json`. A `body_parser` that loads from S3 therefore never applies to jobs: the job gets the pointer and fails with `NoMethodError: undefined method 'safe_constantize' for nil` on every receive; the message comes back until the queue's redrive policy moves it to the dead-letter queue or its retention period ends. The server middleware above works for plain workers and for jobs: `JobWrapper` parses the pointer with `:json`, the middleware replaces it with the job data, and the job runs with its real arguments.

## Error handling

Load the payload in the server middleware, not in a `body_parser`:

- An error in a `body_parser` runs before the server middleware, so [non_retryable_exceptions](Worker-options#non_retryable_exceptions) and `retry_intervals` do not apply to it (see [body_parser](Worker-options#body_parser)). A missing S3 object then fails every receive: the message comes back until the queue's redrive policy moves it to the dead-letter queue or its retention period ends.
- A middleware added with `chain.add` runs inside `NonRetryableException`, so `non_retryable_exceptions` covers its errors. With `non_retryable_exceptions: [Aws::S3::Errors::NoSuchKey]`, a missing object deletes the message on the first receive. For ActiveJob jobs the option belongs to `JobWrapper`: set it through `Shoryuken.default_worker_options` (see [Default worker options](Worker-options#default-worker-options)).

## Cleanup

Let an S3 [lifecycle rule](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) expire the objects. Do not delete the object after the job: `AutoDelete` ignores the result of `delete_messages`, and `delete_messages` only logs a batch entry it could not delete, so a message whose delete failed comes back and its payload can already be gone.

The objects must outlive every message that can still point at them. SQS keeps a message for the queue's `MessageRetentionPeriod`: 4 days by default, 14 days at most. On a standard queue the message keeps its original enqueue timestamp when SQS moves it to a dead-letter queue; on a FIFO queue the timestamp resets there ([message retention periods](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html#understanding-message-retention-periods)). Set the lifecycle expiration longer than the retention period of the queue and of its dead-letter queue. Messages you send back from a dead-letter queue (`shoryuken sqs mv` or `shoryuken sqs requeue`, see [[Shoryuken SQS CLI]]) are new sends: their retention period starts again.
