You can tell Shoryuken to load your Rails application by passing the `-R` or `--rails` flag to the `shoryuken` command.

With `-R`, ActiveJob jobs in `app/jobs` need no `-r`. Unless Rails eager loads (`config.eager_load = true`), Shoryuken does not load classes that `include Shoryuken::Worker` at boot, so they are not registered for their queues: require them with `-r`. See [[ERROR No worker found for queue]].

For middleware and other configurations, you might want to create an initializer:

```ruby
# config/initializers/shoryuken.rb

Shoryuken.configure_server do |config|
  # Point the Rails and Active Job loggers at Shoryuken's logger so they log to the same target
  # Note: this runs while Rails boots, before -L or logfile opens a log file, so with a log file Rails
  #       and Active Job keep logging to stdout while Shoryuken writes the file.
  # Note: this entire block is only run by the processor, so we don't overwrite
  #       the logger when the app is running as usual.

  Rails.logger = ActiveSupport::TaggedLogging.new(Shoryuken::Logging.logger)
  Rails.logger.level = Rails.application.config.log_level
  ActiveJob::Base.logger = Rails.logger

  # config.server_middleware do |chain|
  #  chain.add Shoryuken::MyMiddleware
  # end

  # For dynamically adding queues prefixed by Rails.env 
  # Shoryuken.add_group('default', 25)
  # %w(queue1 queue2).each do |name|
  #   Shoryuken.add_queue("#{Rails.env}_#{name}", 1, 'default')
  # end
end
```

*Note:* In the above case, since we are replacing the Rails logger, it is desired that this initializer runs before other initializers (in case they themselves use the logger). Since, by Rails conventions, initializers are executed in alphabetical order, this can be achieved by prepending the initializer filename with `00_` (assuming no other initializers alphabetically precede this one).

*Note:* Setting `Rails.logger` does not change `ActiveJob::Base.logger`, so without the `ActiveJob::Base.logger` line the Active Job log lines (for example `Performing ...`) still go to the Rails log file. `ActiveSupport::TaggedLogging` keeps `Rails.logger.tagged` working: Shoryuken's logger is a plain `Logger` without it.

## Active Job Support

Yes, Shoryuken supports [Active Job](http://edgeguides.rubyonrails.org/active_job_basics.html)! This means that you can put your jobs in processor-agnostic `ActiveJob::Base` subclasses, and change processors whenever you want (or better yet, switch to Shoryuken from another processor easily!).

It works as expected once your [queuing backend is set](http://edgeguides.rubyonrails.org/active_job_basics.html#alternate-queuing-backends) to `:shoryuken`. Just put your job in `app/jobs`. Here is an example:

```ruby
# app/jobs/process_photo_job.rb
class ProcessPhotoJob < ActiveJob::Base
  queue_as :default

  rescue_from ActiveJob::DeserializationError do |ex|
    Shoryuken.logger.error ex
    Shoryuken.logger.error ex.backtrace.join("\n")
  end

  def perform(photo)
    photo.process_image!
  end
end
```

*Note:* When queueing jobs to be performed in the future (e.g. when setting the `wait` or `wait_until` Active Job options), SQS limits the amount of time to 15 minutes (see [`delay_seconds`](https://docs.aws.amazon.com/sdk-for-ruby/v3/api/Aws/SQS/Client.html#send_message-instance_method)). Shoryuken rounds the delay up to whole seconds, so a job never runs earlier than asked, and a delay over 900 seconds raises `Shoryuken::Errors::InvalidDelayError`; to handle it, rescue `Shoryuken::Errors::InvalidDelayError` or `Shoryuken::Errors::BaseError`. A `wait_until` in the past sends the job at once (delay 0), on standard and FIFO queues. The limit also applies to `retry_on` waits, where a longer wait makes the job run again on each receive while it keeps failing, see [[retry_on waits over 15 minutes|Rails Integration Active Job#retry_on-waits-over-15-minutes]].

*Note:* FIFO queues do not support per-message delays. A job with a delay on a FIFO queue, even a fraction of a second, raises `Shoryuken::Errors::FifoDelayNotSupportedError`. With `retry_on` on a FIFO queue, set `wait: 0`.

*Note:* With the `:shoryuken` adapter, `perform_later` raises any error from the send to SQS when the enqueue is not deferred (see the end of this note). Examples: a queue that does not exist when the process first uses it (`Shoryuken::Errors::QueueNotFoundError`; a queue deleted after that gives an AWS SDK error), or a job over the SQS message size limit (an AWS SDK error; Shoryuken does not check the size). The adapter does not raise `ActiveJob::EnqueueError`, so `successfully_enqueued?` stays `false` and `enqueue_error` stays `nil`. When ActiveJob defers the enqueue until the Active Record transaction commits (`enqueue_after_transaction_commit`), `perform_later` returns the job with `successfully_enqueued?` `true`, and the send and its error happen after the commit. `ShoryukenConcurrentSendAdapter` passes send errors and serialization errors to its error handler instead (see below).

*Note:* When a job leaves a Fiber scheduler set (`Fiber.set_scheduler`), after the job Shoryuken sets back the scheduler the thread had before the job and logs a warning. See [[Fibers Async]].

*Note:* Neither Shoryuken adapter sets `provider_job_id`, so it stays `nil`. The `message_id` that SQS returns is not stored on the job.

### Active Job Queue Name Support

*Note:* Active Job allows you to [prefix the queue names](http://edgeguides.rubyonrails.org/active_job_basics.html#naming-queues) of all jobs. Shoryuken supports this behavior natively. By default, though, queue names defined in the config file (or passed to the CLI), are not prefixed similarly. To have Shoryuken honor Active Job prefixes, you must enable that option explicitly. A good place to do that in Rails is in an initializer:

```ruby
# config/initializers/shoryuken.rb
Shoryuken.active_job_queue_name_prefixing = true
```

Queues configured as a URL (with any scheme, such as the `http://` URLs of ElasticMQ and LocalStack) or an ARN are not prefixed. See [[Queue URL]].

### Active Job Queue Adapters

Shoryuken has two queue adapters, the default uses a synchronous producer, that is set up normally in your rails config as:

```ruby
# config/application.rb
config.active_job.queue_adapter = :shoryuken
```

By default, a new Rails 8 app sets `config.active_job.queue_adapter = :solid_queue` and `config.solid_queue.connects_to = { database: { writing: :queue } }` in `config/environments/production.rb`. The `queue_adapter` line wins over the setting in `config/application.rb`: in production, jobs go to Solid Queue, not to SQS. Delete both lines to use Shoryuken in every environment. Also remove `SOLID_QUEUE_IN_PUMA` from `config/deploy.yml`: a new Rails 8 app sets it there and `config/puma.rb` starts Solid Queue when it is set. With no `connects_to` line, Solid Queue does not find its tables and Puma stops.

You can also set it in `config/initializers` with `Rails.application.config.active_job.queue_adapter`. It takes effect in the app and in `shoryuken start -R`.

There is also a second option to use an async producer:

```ruby
# config/application.rb
config.active_job.queue_adapter = ActiveJob::QueueAdapters::ShoryukenConcurrentSendAdapter.new
```

If you have a lot of jobs to produce, consider using the `ShoryukenConcurrentSendAdapter`, but read how it differs from `:shoryuken` (see below). Another hint for quick job enqueuing for `ActiveRecord` objects is to use a query that only selects the `id`:

```ruby
Rails.application.config.active_job.queue_adapter = ActiveJob::QueueAdapters::ShoryukenConcurrentSendAdapter.new
MyModel.expensive_scope.select(:id).load.each { |obj| MyJob.perform_later(obj) }
```

`ShoryukenConcurrentSendAdapter` sends each job to SQS in the background and returns at once. When Shoryuken stops, it waits for the sends that are still running, so jobs enqueued just before the stop (for example by a worker) reach SQS. This wait shares `timeout` with the wait for busy workers: it gets only the time that is left, so none when Shoryuken kills busy workers. See [[Signals]] for how long a stop can take. When the time runs out, Shoryuken logs `Timed out draining in-flight ActiveJob sends; some may not have been delivered`. A job that stops at shutdown for [[ActiveJob Continuations]] sends its resume through this wait, and Shoryuken has already deleted the message the job was received from. If the time runs out before the resume is sent, the job is lost.

To wait for the pending sends in your own shutdown sequence, call `wait_for_pending_sends`. It returns `true` when all sends finished, or `false` when the timeout (in seconds, optional) ran out first. A failed send counts as finished; it goes to the adapter's error handler, which by default logs a warning with the job class, the job ID, the queue and the error. The warning has the job arguments only when the job allows it with ActiveJob `log_arguments`.

A process that does not run Shoryuken, such as a script, a rake task, `rails runner` or a console, does not wait: when it exits, it drops the sends that are still running, and nothing is logged. Call `wait_for_pending_sends` before such a process exits:

```ruby
ActiveJob::Base.queue_adapter.wait_for_pending_sends(5)
```

`ShoryukenConcurrentSendAdapter` also differs from `:shoryuken` in these ways:

- It serializes the job on the send thread, after `perform_later` returns. An argument that you change after `perform_later` can change the job that is sent: `MyJob.perform_later(ids)` followed by `ids.clear` can send the job with an empty list. An argument that cannot be serialized does not raise: `perform_later` returns, and the `ActiveJob::SerializationError` goes to the error handler.
- On a FIFO queue, it does not keep the order of the jobs in a message group: each job is sent separately on a thread pool, so SQS can get them in a different order. If the order matters, use `:shoryuken`. See [[FIFO Queues]].
- `ActiveJob.perform_all_later` is synchronous: it uses the batch send of `:shoryuken`, and its errors do not go to the error handler. See [[Bulk Enqueuing]].

### Set SQS SendMessage parameters with `.set`

```ruby
MyJob.set(message_group_id: 'abc123',
          message_deduplication_id: 'dedupe',
          message_attributes: {
            'key' => {
              string_value: 'myvalue',
              data_type: 'String'
            }
          })
     .perform_later(123, 'abc')
```

When you enqueue the same job instance again (for example with `job.enqueue` after you change `job.arguments`), the adapter sends the current job. It builds the message body, the delay and the generated FIFO `message_deduplication_id` again for each send. The parameters you set with `.set` still apply. To change one for the next send, pass it to `enqueue`, for example `job.enqueue(message_group_id: 'other')`.

A `retry_on` retry and an [[ActiveJob Continuations]] resume keep the `message_group_id` and the custom `message_attributes` of the message the job was received from. The `message_deduplication_id` is not kept. On a FIFO queue, the retry or resume gets a generated one while `Shoryuken.active_job_fifo_message_deduplication` or `Shoryuken.fifo_message_deduplication` is `true` (both default to `true`, see [[FIFO deduplication|Rails Integration Active Job#fifo-deduplication]]). With both at `false`, it is sent without one, also when the first send had one from `.set`, so the queue needs `ContentBasedDeduplication`.

The SQS parameters you set with `.set` do not apply to `ActiveJob.perform_all_later`. A `wait` or `wait_until` set with `.set` on the job instance applies. See [[Bulk Enqueuing]].

### FIFO deduplication

For FIFO queues, the adapter derives a `message_deduplication_id` from the serialized job (without `job_id` and `enqueued_at`). So two enqueues of the same job class with the same arguments within the SQS 5-minute deduplication window collapse into one. To turn this off:

```ruby
# config/initializers/shoryuken.rb
Shoryuken.active_job_fifo_message_deduplication = false
```

Each enqueue then still gets a `message_deduplication_id` while `Shoryuken.fifo_message_deduplication` is `true` (the default): a SHA-256 hash of the full message body. The body includes the unique `job_id`, so SQS does not deduplicate the enqueues. With both settings at `false`, give a `message_deduplication_id` with `.set`, or enable `ContentBasedDeduplication` on the queue. See [[FIFO Queues]].

### More features

The adapter also supports bulk enqueuing with `ActiveJob.perform_all_later` ([[Bulk Enqueuing]]), ActiveJob Continuations ([[ActiveJob Continuations]]) and CurrentAttributes persistence ([[CurrentAttributes]]).

## How to use [`retry_on`](https://edgeguides.rubyonrails.org/active_job_basics.html#retrying-or-discarding-failed-jobs)

`retry_on` sends a failed job again as a new message. `attempts` includes the first run, so `attempts: 3` sends the job again 2 times. What happens after the last attempt depends on whether `retry_on` has a block:

- **Without a block**, ActiveJob raises the error again. Shoryuken does not delete the message. With a [redrive policy](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html) on the queue, SQS moves the message to the dead-letter queue (DLQ) only after `maxReceiveCount` receives, and each receive runs the job again. Without one, SQS delivers the message again after each visibility timeout.
- **With a block**, ActiveJob calls the block and does not raise the error. The error does not reach Shoryuken, the adapter deletes the message (`auto_delete`), and the message never goes to the DLQ.

To send exhausted jobs to the DLQ, omit the block, or raise the error again in it. Then each receive before the move to the DLQ also calls the block again, so a log line or an alert in the block runs once per receive:

```ruby
class MyJob < ActiveJob::Base
  retry_on StandardError, attempts: 3 do |job, error|
    Rails.logger.error("#{job.class.name} failed: #{error.message}")
    raise error # Shoryuken keeps the message, so the redrive policy can move it to the DLQ
  end

  def perform
    # ...
  end
end
```

On a FIFO queue, the move to the DLQ breaks the order of the message group, see [[FIFO Queues|FIFO Queues#failures-and-dead-letter-queues]].

### `retry_on` waits over 15 minutes

A `retry_on` wait over 15 minutes makes the job run again on each receive while it keeps raising that error. The retry's enqueue raises `Shoryuken::Errors::InvalidDelayError` inside the worker, so Shoryuken does not delete the message. SQS delivers the original message again with the same `retry_on` attempt count, so `retry_on` computes the same wait and fails the same way on each receive. The attempts never run out, the `retry_on` block never runs, and logs and exception handlers get `Shoryuken::Errors::InvalidDelayError`, not the job's error (the job's error is its `cause`). The loop ends when a run finishes without raising (for example the job succeeds) and Shoryuken deletes the message, when a redrive policy moves the message to the DLQ, or when the message retention period ends.

This happens with:

- `wait: :polynomially_longer` and `attempts: 7` or more: the 6th retry waits 1298 s (`6**4 + 2`) or more.
- A fixed `wait:` close to 15 minutes, for example `wait: 15.minutes`, when `retry_jitter` is 0.15 (the Rails default with `load_defaults` 6.1 or later): the jitter adds up to 15% to the wait.

Keep every `retry_on` wait at 900 s or less, jitter included, and set a redrive policy on the queue. ActiveJob adds no jitter to a `wait:` lambda:

```ruby
retry_on Timeout::Error, wait: ->(executions) { [executions**4 + 2, 900].min }, attempts: 10
retry_on Net::OpenTimeout, wait: 15.minutes, jitter: 0, attempts: 5
```

### `executions` and SQS redeliveries

Under Shoryuken, a job's `executions` counts ActiveJob's own runs plus one for each SQS redelivery of the same message. It grows by one on each `retry_on` retry, as in plain ActiveJob. It also grows by one each time SQS delivers the same message again: after an error that `retry_on` does not handle, or after a visibility timeout.

`retry_on` does not count its attempts in `executions`. It keeps one counter per `retry_on` in `exception_executions`, so redeliveries do not use up `retry_on` attempts.

For example, a job with `retry_on RetryableError, attempts: 5` that fails four times and then succeeds:

| Run | Result | `executions` | `retry_on` attempts used before the run |
| ----- | -------- | -------------- | ----------------------------------------- |
| 1 | Raises `RetryableError` | 1 | 0 |
| 2 | Raises `RetryableError` | 2 | 1 |
| 3 | Raises an error that `retry_on` does not handle; SQS redelivers the message | 3 | 2 |
| 4 | Raises `RetryableError` | 4 | 2 |
| 5 | Succeeds | 5 | 3 |
