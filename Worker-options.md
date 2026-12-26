*Note:* `shoryuken_options` is only available in Shoryuken workers. It is not supported in [[Active Job jobs|Rails Integration Active Job]].

## Option validation

`shoryuken_options` checks its keys and the [`body_parser`](#body_parser) value when the worker class loads. An unknown key or an unsupported `body_parser` value raises `Shoryuken::Errors::InvalidConfigurationError`, so the worker class does not load and `shoryuken start` stops before it processes messages. `shoryuken check` prints the error after `[FAIL]` and exits with status 1. The other option values are not checked.

```ruby
class MyWorker
  include Shoryuken::Worker

  # Mistyped auto_delete: raises Shoryuken::Errors::InvalidConfigurationError
  shoryuken_options queue: 'my_queue', auto_delte: true
end
```

The error names the worker and the key, `MyWorker.auto_delte`, with the message `is not a known worker option`.

The `body_parser` value is checked on the worker's options merged with `Shoryuken.default_worker_options`, so an unsupported value fails also when the worker inherits it or it comes from `default_worker_options`. The error names the worker and the key, `MyWorker.body_parser`, with the message `needs to be nil, :json, :text, a Proc or an object that responds to parse or load`.

The known worker option keys are [`queue`](#queue), `delete` (an alias of [`auto_delete`](#auto_delete)), [`auto_delete`](#auto_delete), [`auto_visibility_timeout`](#auto_visibility_timeout), [`retry_intervals`](#retry_intervals), [`batch`](#batch), [`body_parser`](#body_parser) and [`non_retryable_exceptions`](#non_retryable_exceptions).

This applies to worker options only. An unknown global or group key only logs a warning (see [[Option validation|Shoryuken options#option-validation]] in [[Shoryuken options]]). For what to check before you upgrade, see [[Unknown worker option keys raise|Upgrading to 8.0#unknown-worker-option-keys-raise]].

## Default worker options

`Shoryuken.default_worker_options` is a Hash of defaults for `shoryuken_options`. The built-in defaults are `queue` `'default'`, `delete` `false`, `auto_delete` `false`, `auto_visibility_timeout` `false`, `retry_intervals` `nil` and `batch` `false`.

```ruby
# config/initializers/shoryuken.rb, which runs before the workers load
# String keys, as in the built-in defaults
Shoryuken.default_worker_options.merge!('auto_delete' => true, 'body_parser' => :json)
```

When a worker class calls `shoryuken_options`, it takes a copy of the options at that moment. Later changes to `default_worker_options` do not reach that copy. The options a worker uses:

- Neither the worker nor a parent class called `shoryuken_options`: the current defaults.
- The worker called it: its copy, which is its own options merged into its parent's copy when a parent class called it, otherwise into the defaults.
- Only a parent class called it: the parent's copy.

So set the defaults before the worker classes load, for example in a Rails initializer (with `-R`) or in a `-r` file before it requires the workers.

For ActiveJob jobs the options belong to `Shoryuken::ActiveJob::JobWrapper`, not to the job class: the wrapper calls `shoryuken_options` when it loads. With `-R`, Shoryuken requires `config/application.rb`, then the ActiveJob adapter that loads the wrapper, then `config/environment.rb`, which runs the initializers; `-r` files load after that. So a default that must reach ActiveJob jobs goes in `config/application.rb`: one set in an initializer or a `-r` file is too late. The wrapper sets `body_parser` `:json` and `auto_delete` `true` itself, and its own options win over the defaults: a default for these two keys never reaches ActiveJob jobs.

A non-String key in `default_worker_options` has no effect: workers read these options with String keys. `shoryuken check` and `shoryuken start` reject such a key (see [[Check the configuration|Shoryuken options#check-the-configuration]] in [[Shoryuken options]]); keys written after the CLI has booted, or in a process that runs neither `check` nor `start`, are not checked. An unknown String key is not reported: [Option validation](#option-validation) checks only the keys passed to `shoryuken_options` and the merged `body_parser` value.

## Options

### queue

Default: `default`

The `queue` option associates a queue with a worker.

```ruby
class HelloWorker
  include Shoryuken::Worker
  
  shoryuken_options queue: 'hello'
end
```

You can also pass a block to define the queue:

```ruby
shoryuken_options queue: ->{ "#{ENV['RAILS_ENV']}-hello" }
shoryuken_options queue: ->{ "#{Socket.gethostname}-hello" }
```

Or an array to associate multiple queues to a single worker:

```ruby
shoryuken_options queue: %w[queue1 queue2 queue3]
```

A worker with several queues needs the `queue:` option for `perform_async`, `perform_in` and `perform_at`. Without it, they raise `Shoryuken::Errors::QueueNotSpecifiedError`:

```ruby
MyWorker.perform_async(body)                  # Shoryuken::Errors::QueueNotSpecifiedError: MyWorker has several queues (queue1, queue2, queue3): pass the queue: option to choose one
MyWorker.perform_async(body, queue: 'queue2') # sends to queue2
```

This also applies to a block that returns an array. Shoryuken calls the block once, when `shoryuken_options` runs. An array with one queue sends to that queue. An empty array has no queue: without `queue:`, sending raises `Shoryuken::Errors::QueueNotSpecifiedError` with `MyWorker has no queue: pass the queue: option`.

The inline executor (`Shoryuken::Worker::InlineExecutor`, see [[Shoryuken Inline adapter]]) raises the same errors.

### auto_delete

Default: `false`

When it is enabled, Shoryuken auto deletes messages after their consumption, but only when no exception reaches the `AutoDelete` middleware. A server middleware added with `chain.add` runs inside `AutoDelete`: when it rescues an exception of the worker and does not raise it again, the message is deleted. See [[Middleware]].

As `auto_delete` is `false` by default, remember to set it to `true` or call `sqs_msg.delete` before ending the `perform` method, otherwise, the messages will get back to the queue, becoming available to be consumed again.

*Note:* `auto_delete` is `true` by default when using Active Job.

### batch

Default: `false`

When `batch` is `true`, Shoryuken sends the messages in batches instead of individually.

One of the advantages of `batch` is when you use APIs that accept batch, for example [Keen IO](http://keen.io).

```ruby
class KeenIOWorker
  include Shoryuken::Worker

  shoryuken_options queue: 'keen-io', auto_delete: true, batch: true, body_parser: :json

  def perform(sqs_msgs, events)
    Keen.publish_batch('stats' => events)
  end
end
```

The `perform` method of a batch worker takes two arguments, `(sqs_msgs, bodies)`: the messages and their bodies, as arrays. `shoryuken check` fails for a batch worker of a configured queue whose `perform` cannot take them (see [[Check the configuration|Shoryuken options#check-the-configuration]]).

If you are using a custom middleware, check [[Middleware]], the `sqs_msg` and `body` are arrays when `batch=true`.

Another important observation regarding batchable workers is if one of your messages causes an exception, consequently `auto_delete` will not be executed for any message.

### body_parser

Default: `:text`

The `body_parser` allows you to parse the body before calling the `perform` method. It accepts:

- `:json`: the body is parsed with `JSON.parse`.
- `:text` or no value: the body is passed as the raw String.
- A Proc or lambda: it is called with the `Shoryuken::Message`, not the body String. Read the body with `sqs_msg.body`.
- An object that responds to `.parse` or `.load`: it is called with the body String. When the object responds to both, `.parse` is used.

```ruby
shoryuken_options body_parser: :json

shoryuken_options body_parser: ->(sqs_msg){ REXML::Document.new(sqs_msg.body) }

shoryuken_options body_parser: JSON
```

*Note:* `YAML` responds to both, so `body_parser: YAML` calls `YAML.parse` and gives a Psych document tree, not a Hash. For YAML, use a Proc:

```ruby
shoryuken_options body_parser: ->(sqs_msg) { YAML.safe_load(sqs_msg.body) }
```

The same forms apply to [`batch`](#batch) workers, where each message gets its own parsed body. Middleware gets the same parsed body as `perform`.

Any other value (for example `:JSON`, `'json'` or `JSON.method(:parse)`) raises an error when the worker class loads (see [Option validation](#option-validation)).

Shoryuken parses the body before the server middleware chain runs. When the parser raises (for example `JSON::ParserError` with `body_parser: :json`), no server middleware runs and `perform` is not called, so [`non_retryable_exceptions`](#non_retryable_exceptions) and [`retry_intervals`](#retry_intervals) do not apply. The error goes to [[exception_handlers|Shoryuken options#exception_handlers]], and the message is not deleted: it is received again after its visibility timeout, or moves to the dead-letter queue by the queue's redrive policy. In a batch worker, the bodies of all messages are parsed before `perform`, so one body that fails to parse fails every message of the batch.

For a queue that can get bodies that your parser rejects, use `:text` and parse the body in `perform`, where you can handle the error for each message.

### auto_visibility_timeout

Default: `false`

Although I strongly recommend setting the [visibility timeout](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/AboutVT.html) to a nice long value, sometimes we cannot control it. So, for these cases, you can enable the `auto_visibility_timeout` by setting its value to `true`.

When it is enabled, 5 seconds before the message's visibility timeout expires, Shoryuken will reset it to its original value again. With a visibility timeout of 5 seconds or less, the reset runs at half the timeout instead; with 0 or less, Shoryuken logs a warning and does not extend. Shoryuken reads the timeout from the queue when no receive-time `visibility_timeout` is set; when that read fails with `Aws::SQS::Errors::ServiceError` or `Seahorse::Client::NetworkingError`, it logs `Not auto-extending visibility for <queue>/<message id>: could not read its visibility timeout` at WARN level and runs the job without extending. Any other error from the read fails the job. When the read or the reset fails and the job runs longer than the visibility timeout, the message can become visible while the job still runs and be processed again; how long the SDK retries the reset before giving up depends on the retry mode (see [[Retries of the AWS SDK|Configure the AWS Client#retries-of-the-aws-sdk]]).

That timeout is the `visibility_timeout` set for the queue or its group in [[sqs_client_receive_message_opts|Receive Message options]], the timeout the message was received with. Without one, it is the queue's `VisibilityTimeout`.

> Be generous while configuring the default visibility_timeout for a queue. If your worker in the worst case takes 2 minutes to consume a message, set the visibility_timeout to at least 4 minutes. It does not hurt and it will be better than having the same message being consumed more than the expected.
> <http://www.pablocantero.com/blog/2014/11/29/sqs-to-the-rescue/>

*Note:* This feature is not supported when using [[batch=true|Worker options#batch]].

To enable it for ActiveJob jobs with `-R`, set `Shoryuken.default_worker_options` in `config/application.rb` (see [Default worker options](#default-worker-options)). The default also turns it on for every Shoryuken worker that does not set the option itself.

### retry_intervals

Default: `nil`

If a worker raises an exception while consuming a message, and does not delete the message, [this message will be available to be consumed again after its visibility timeout expiration](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/AboutVT.html).

But if you want to increase or decrease the next time a failing message will be available to be consumed again, you can use `retry_intervals` to implement an [exponential backoff](https://en.wikipedia.org/wiki/Exponential_backoff).

*Note:* This feature is not supported when using [[batch=true|Worker options#batch]].

```ruby
shoryuken_options retry_intervals: [300, 1200, 3600] # 5.minutes, 20.minutes and 1.hour
shoryuken_options retry_intervals: ->(attempts) { calculate_next_attempt_interval(attempts) }
```

`attempts` is the message's `ApproximateReceiveCount`. With an array, the first failure uses the first interval, the second failure the second one, and so on. When the attempts outnumber the intervals, Shoryuken uses the last interval. The array length is not a retry limit: unless the error matches [`non_retryable_exceptions`](#non_retryable_exceptions), a message that keeps failing is retried at the last interval until the queue's redrive policy moves it to the dead-letter queue or its retention period ends. See [[Retrying a message]] for how to limit retries. A lambda that returns `nil` (or `false`) does not retry the message with a backoff: it becomes visible again after the visibility timeout it was received with. That is the queue's `VisibilityTimeout`, or the `visibility_timeout` in [[Receive Message options]] when one is set for the queue or its group. A lambda that raises is handled the same way: Shoryuken logs `retry_intervals raised for <message id>: <error class>: <message>` and raises the worker's error again.

A failure that is retried with backoff is logged and does not reach [[exception_handlers|Shoryuken options#exception_handlers]].

Keep in mind that Amazon SQS does not officially support exponential backoff, it is something implemented in Shoryuken using the [visibility Timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/AboutVT.html), which can be extended to up to 12 hours. If your interval exceeds the [12 hour maximum](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_ChangeMessageVisibility.html), Shoryuken will automatically cap it to the maximum allowed.

### non_retryable_exceptions

Default: `nil`

When the worker raises one of these exceptions, Shoryuken logs a warning and deletes the message at once, instead of letting it be retried. It accepts an array of exception classes or a lambda that receives the exception and returns `true` for a non-retryable one.

```ruby
class MyWorker
  include Shoryuken::Worker

  shoryuken_options queue: 'my_queue',
                    non_retryable_exceptions: [InvalidInputError, ActiveRecord::RecordNotFound]

  # Or decide per exception
  # shoryuken_options queue: 'my_queue',
  #                   non_retryable_exceptions: ->(error) { error.message.include?('permanent') }

  def perform(sqs_msg, body)
    # ...
  end
end
```

It also works with `batch: true`: all messages of the batch are deleted. It takes precedence over [`retry_intervals`](#retry_intervals).

It does not apply to an error of the [`body_parser`](#body_parser): the body is parsed before the server middleware and the worker run.
