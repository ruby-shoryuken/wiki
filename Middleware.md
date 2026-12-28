## Basic middleware

```ruby
class MyMiddleware
  def call(worker_instance, queue, sqs_msg, body)
    puts 'Before work'
    yield
    puts 'After work'
  end
end
```

Shoryuken builds a new instance of each middleware for every message it processes (one per batch for a [[batch|Worker options#batch]] worker), so do not keep state between messages in instance variables.

A middleware can change the parsed `body` in place, for example with `body.replace(...)`: the later middleware and `perform` see the change. Assigning a new object to the `body` argument has no effect. See [[Large payloads]].

### Registering a global middleware

```ruby
Shoryuken.configure_server do |config|
  config.server_middleware do |chain|
    chain.add MyMiddleware
    # chain.remove MyMiddleware
    # chain.add MyMiddleware, foo: 1, bar: 2
    # chain.insert_before MyMiddleware, MyMiddlewareNew
    # chain.insert_after MyMiddleware, MyMiddlewareNew
  end
end
```

Arguments after the class are passed to its `new` as positional arguments, so `chain.add MyMiddleware, foo: 1, bar: 2` calls `MyMiddleware.new({ foo: 1, bar: 2 })`. Define `initialize(options)`, not keyword arguments. `chain.add` ignores a class that is already in the chain. `chain.prepend MyMiddleware` adds it at the start of the chain.

Middleware runs in chain order: the first one in the chain wraps all the others and the worker.

### Registering per worker middleware

```ruby
class MyWorker
  include Shoryuken::Worker

  def perform(sqs_mg, body)
    # ...
  end

  server_middleware do |chain|
    # This adds `MyWorkerSpecificMiddleware` to a copy of the global chain
    # if you want to run only `MyWorkerSpecificMiddleware` for this worker
    # you can `chain.clear`
    # or to remove specific middleware for this worker you can `chain.remove OtherMiddleware`
    chain.add MyWorkerSpecificMiddleware
  end
end
```

The worker chain is a copy of the global chain, taken when the worker class runs its `server_middleware` block. Global middleware added after that does not reach this worker, so register global middleware before your worker classes load. A subclass of the worker does not get this chain: it starts from a new copy of the global chain, although it inherits the `shoryuken_options`.

## Rejecting messages with a middleware

If you do not `yield` in a middleware, the later middleware and the worker do not run. A middleware added with `chain.add` runs inside `AutoDelete` (see [Built-in middleware](#built-in-middleware)), so when the worker has [[auto_delete|Worker options#auto_delete]] on, `AutoDelete` still deletes the message. Shoryuken runs Active Job jobs with `auto_delete` on. To keep the message, so that SQS delivers it again after the visibility timeout, add the middleware with `chain.prepend`.

```ruby
class RejectInvalidMessagesMiddleware
  def call(worker_instance, queue, sqs_msg, body)
    if valid?(sqs_msg)
      # will consume the message
      yield
    else
      # the worker does not run; delete the message here
      Shoryuken.logger.info "sqs_msg '#{sqs_msg.message_id}' is invalid and was rejected"
      sqs_msg.delete
    end
  end
end
```

*Note:* When [[batch is enabled|Worker options#batch]], the `sqs_msg` and `body` arguments are arrays.

*Note:* Shoryuken parses the body before the middleware chain runs. A body that fails to parse never reaches a middleware, so a middleware cannot reject or handle it. See [[body_parser|Worker options#body_parser]].

## Built-in middleware

The default server chain holds, in this order:

| Middleware | What it does |
| ---------- | ------------ |
| `Shoryuken::Middleware::Server::Timing` | Logs when processing starts and how long it took. Warns `exceeded the visibility timeout by N ms` when a job takes longer than the configured visibility timeout (the `visibility_timeout` in [Receive Message options](Receive-Message-options) when one is set for the queue or its group, else the queue's `VisibilityTimeout` attribute), unless the job raises an error that no later middleware handles. Without a receive-time `visibility_timeout`, the attribute is read with one `GetQueueAttributes` request per job or once per queue with [cache_visibility_timeout](Shoryuken-options#cache_visibility_timeout). When that read fails with `Aws::SQS::Errors::ServiceError` or `Seahorse::Client::NetworkingError`, Shoryuken logs `Could not read the visibility timeout of <queue>: <message> (<class>)` at WARN level and skips the check: the finished job still logs `completed in`, not `failed in`, and the error does not reach [exception_handlers](Shoryuken-options#exception_handlers). Any other error from the read still fails the job. The check is skipped for non-batch workers with [auto_visibility_timeout](Worker-options#auto_visibility_timeout); batch workers with it on still get it. A `visibility_timeout` set in a polling strategy's `QueueConfiguration` ([Polling strategies](Polling-strategies)), or a `change_visibility(visibility_timeout:)` call inside a job, is not tracked. See [Keep the visibility timeout longer than your longest job](Best-Practices#keep-the-visibility-timeout-longer-than-your-longest-job). |
| `Shoryuken::Middleware::Server::NonRetryableException` | Deletes the message when the worker raises one of its [non_retryable_exceptions](Worker-options#non_retryable_exceptions) |
| `Shoryuken::Middleware::Server::ExponentialBackoffRetry` | Applies the worker's [retry_intervals](Worker-options#retry_intervals) |
| `Shoryuken::Middleware::Server::AutoDelete` | Deletes the message after success when [auto_delete](Worker-options#auto_delete) is on |
| `Shoryuken::Middleware::Server::AutoExtendVisibility` | Extends the visibility timeout when [auto_visibility_timeout](Worker-options#auto_visibility_timeout) is on |
| `Shoryuken::Middleware::Server::ActiveRecord` | Returns ActiveRecord connections to the pool after each message (once per batch for a `batch: true` worker). Added only when `ActiveRecord::Base` is defined |

The four option-based middleware do nothing for a worker that does not use the option. Use `chain.remove` or `chain.insert_before` with these class names to change the default chain.

## Client middleware

Client middleware runs before Shoryuken sends a message. Its `call` gets the SendMessage parameters hash (`queue_url`, `message_body`, `message_attributes` and the other parameters), with `message_body` already a String. Change the hash in place to change the body or the message attributes, then `yield` to send. If it does not `yield`, the message is not sent.

```ruby
class SentByMiddleware
  def call(options)
    options[:message_attributes] ||= {}
    options[:message_attributes]['sent_by'] = { string_value: 'web', data_type: 'String' }
    yield
  end
end

Shoryuken.client_middleware do |chain|
  chain.add SentByMiddleware
end
```

Register it outside `configure_server` and `configure_client`, or in `Shoryuken.configure`, so it applies in every process that sends messages. Middleware added only in `configure_client` does not run when a job sends a message from the Shoryuken process.

Client middleware runs for:

- `Shoryuken::Queue#send_message` (see [[Sending a message]])
- `perform_async` and `perform_in` of a worker, when they send to SQS (not with `Shoryuken::Worker::InlineExecutor`)
- Active Job `perform_later`
- `Shoryuken::Queue#send_messages` (see [[Sending a message]])
- Active Job `perform_all_later` (see [[Bulk Enqueuing]])

`send_messages` and `perform_all_later` send in batches. For them, the middleware runs once for each message, before the batch request. Its `call` gets the batch entry (`id`, `message_body` and the other parameters) with `queue_url` added. Here `yield` does not send: code after `yield` runs before the batch is sent, so it does not see the send result or its errors. A message whose middleware does not `yield` is left out of the batch. When no message is left, Shoryuken sends no request.
