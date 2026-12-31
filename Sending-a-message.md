There are a couple ways to send a message using Shoryuken.

## Using `perform_async`

```ruby
MyWorker.perform_async('Pablo')
```

it also accepts a Hash as a parameter, which is automatically converted into JSON:

```ruby
MyWorker.perform_async(field: 'test', other_field: 'other')
```

It is also possible to override where the job is queued to with an options hash:

```ruby
MyWorker.perform_async('Pablo')                     # will queue to the worker's queue
MyWorker.perform_async('Pablo', queue: 'important') # will queue to the 'important' queue
```

A worker with several queues needs `queue:` (see [[queue|Worker options#queue]] in [[Worker options]]).

## Or using the queue object directly, which wraps [Aws::SQS::Client](https://docs.aws.amazon.com/sdk-for-ruby/v3/api/Aws/SQS/Client.html)

```ruby
# To send a single message
Shoryuken::Client.queues('default').send_message('msg 1')

# To send a single message as a Hash you need to put it in a hash with `message_body` as the key.
Shoryuken::Client.queues('default').send_message(message_body: { example: "data" })

# To send multiple messages
Shoryuken::Client.queues('default').send_messages(['msg 1', 'msg 2'])
```

`send_message` and `send_messages` do not change the Hash or the batch entries you pass, so you can reuse them for the next message. Client middleware that changes a nested Hash in place (for example `message_attributes`) still changes the one you passed, so a reused Hash carries the middleware's change to the next message. See [[Client middleware|Middleware#client-middleware]].

### Sending a message directly for ActiveJob workers

In the case that the job message is generated outside of your Rails Shoryuken via ActiveJob environment (like from a serverless function), you can still send a message to be processed by your workers.

```ruby
queue_name = 'my-queue'

job_args = {
  "job_class": "MyActiveJob",
  "job_id": SecureRandom.uuid,
  "provider_job_id": nil,
  "queue_name": queue_name,
  "priority": nil,
  "arguments": [
    {
      "arg1": 'arg1 value',
      "arg2": 'arg2 value',
      "arg3": 'arg3 value',
      "_aj_symbol_keys": [
        'arg1',
        'arg2',
        'arg3',
      ]
    }
  ],
  "executions": 0,
  "locale": "en"
}

message = { 
  message_body: job_args,
  message_attributes: {
    shoryuken_class: {
      string_value: 'Shoryuken::ActiveJob::JobWrapper',
      data_type: "String"
    }
  }
}

Shoryuken::Client.queues(queue_name).send_message(message)
```

Shoryuken runs `Shoryuken::ActiveJob::JobWrapper` for this message only on a queue that it is registered for, or on a queue with no registered worker. Else it runs the worker registered for the queue (see [[How the default registry picks the worker|Worker registry#how-the-default-registry-picks-the-worker]]).

## Delaying a message

You can delay a message up to 15 minutes. Shoryuken rounds the delay up to whole seconds, and a delay over 900 seconds raises `Shoryuken::Errors::InvalidDelayError`. A time in the past or a negative interval sends the message at once (delay 0).

```ruby
MyWorker.perform_in(60, 'Pablo') # 60 seconds
MyWorker.perform_at(Time.now + 300, 'Pablo')
```

FIFO queues do not support per-message delays: a delay on a FIFO queue raises `Shoryuken::Errors::FifoDelayNotSupportedError`, and the message is not sent. A time in the past, a negative interval or an interval of 0 still sends the message.

The inline executor ignores the delay, see [[Shoryuken Inline adapter]].

## FIFO queues

For a FIFO queue, Shoryuken sets the Message Group ID to `ShoryukenMessage` and the Message Deduplication ID to a SHA-256 hash of the body when you do not pass them (turn off the second with `Shoryuken.fifo_message_deduplication = false`). See [[FIFO Queues]].

## AWS credentials

Check [AWS credentials](https://docs.aws.amazon.com/sdk-for-ruby/v3/developer-guide/setup-config.html) to make sure you have your aws-sdk before sending messages.
