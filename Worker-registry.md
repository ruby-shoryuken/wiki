For retrieving which worker to call for each queue/message, Shoryuken uses [`DefaultWorkerRegistry`](https://github.com/ruby-shoryuken/shoryuken/blob/main/lib/shoryuken/default_worker_registry.rb), this is the default behavior, but if you have a special need, you can set a custom one.

## How the default registry picks the worker

With `DefaultWorkerRegistry`, Shoryuken runs the class named in the `shoryuken_class` message attribute only when that class is a worker registered for any queue, not only for the message's queue. A worker is registered by its own `shoryuken_options` call, for its `queue`, or by `Shoryuken.register_worker(queue, worker_class)`. Without `queue` in the call, a subclass is registered for its parent's `queue`. Any other worker is registered for the `queue` of `Shoryuken.default_worker_options`, which is `default` unless you change it (see [[Default worker options|Worker options#default-worker-options]]). Shoryuken runs `Shoryuken::ActiveJob::JobWrapper` only on a queue that it is registered for, or on a queue with no registered worker.

Otherwise Shoryuken runs the worker registered for the message's queue and logs a warning. For a rejected `Shoryuken::ActiveJob::JobWrapper` the warning reads `Shoryuken::ActiveJob::JobWrapper from the shoryuken_class message attribute is not registered for <queue>, using <Worker> registered for <queue>`. For any other rejected class it reads `<Class> from the shoryuken_class message attribute is not a worker registered for a queue, using <Worker> registered for <queue>`; when the queue has no registered worker, it ends with `, and no worker is registered for <queue>` instead of `using <Worker> registered for <queue>`. In these warnings `<Class>` has its control characters escaped (a newline shows as `\n`) and text longer than 200 characters cut to 200 and marked with `...`. A class that is not a worker is never instantiated. For a message without the attribute, Shoryuken runs the worker registered for its queue without a warning. For a batch, Shoryuken ignores the `shoryuken_class` attribute and always runs the worker registered for the queue, without a warning.

- A subclass that inherits its queue and does not call `shoryuken_options` itself is not registered: call `shoryuken_options` in the subclass (it registers for the inherited queue), or register it with `Shoryuken.register_worker`.
- `JobWrapper` is registered, when it loads, for the `queue` of `Shoryuken.default_worker_options` (`default` unless you change it before then; see [[Default worker options|Worker options#default-worker-options]]), and for a job's queue when the process sends that job. So on any other queue that has a registered worker of its own, Shoryuken runs that worker for the jobs' messages until `JobWrapper` is registered for the queue: by a job that the process sends there, or by `Shoryuken.register_worker(queue, Shoryuken::ActiveJob::JobWrapper)`. Register `JobWrapper` before the queue's own worker: the last class registered for a queue runs messages without the `shoryuken_class` attribute, so the queue's own worker must be the last one registered.

## Extending the default registry

A custom registry subclasses `Shoryuken::DefaultWorkerRegistry` and overrides the methods it needs. The example below overrides `fetch_worker` and calls `super` to keep the default lookup (see [How the default registry picks the worker](#how-the-default-registry-picks-the-worker)).

```ruby
class CustomWorkerRegistry < Shoryuken::DefaultWorkerRegistry
  def fetch_worker(queue, message)
    super || FallbackWorker.new
  end
end

class FallbackWorker
  include Shoryuken::Worker

  def perform(sqs_msg, body)
    # ...
  end
end
```

`fetch_worker` gets the queue name and a `Shoryuken::Message`, or an Array of messages for a `batch: true` worker. It returns a worker instance. When it returns `nil`, Shoryuken logs `No worker found for <queue>` and calls no worker.

## Setting the registry

Register it in your initializer:

```ruby
# config/initializers/shoryuken.rb
Shoryuken.worker_registry = CustomWorkerRegistry.new
```

Set it before your worker classes load: each `shoryuken_options` call registers the worker in the registry that is set at that moment.
