For retrieving which worker to call for each queue/message, Shoryuken uses [`DefaultWorkerRegistry`](https://github.com/ruby-shoryuken/shoryuken/blob/main/lib/shoryuken/default_worker_registry.rb), this is the default behavior, but if you have a special need, you can set a custom one.

## How the default registry picks the worker

`DefaultWorkerRegistry` runs the class named in the `shoryuken_class` message attribute only when that class is a worker registered for any queue, not only for the message's queue. A worker is registered by its own `shoryuken_options` call, for its `queue`, or by `Shoryuken.register_worker(queue, worker_class)`. Without `queue` in the call, a subclass uses its parent's `queue`, and any other worker the `queue` of `Shoryuken.default_worker_options`, `default` unless you change it (see [[Default worker options|Worker options#default-worker-options]]). `Shoryuken::ActiveJob::JobWrapper` runs only on a queue that it is registered for, or on a queue with no registered worker.

Otherwise the message runs the worker registered for its queue, and Shoryuken logs a warning that names the class from the attribute. A class that is not a worker is never instantiated. A message without the attribute also runs the worker registered for its queue.

- A worker that is not registered for any queue does not run: its messages go to the worker registered for their queue. This includes a subclass that inherits its queue and does not call `shoryuken_options` itself: call `shoryuken_options` in the subclass (it registers for the inherited queue), or register it with `Shoryuken.register_worker`.
- `JobWrapper` is registered, when it loads, for the `queue` of `Shoryuken.default_worker_options` (`default` unless you change it), and for a job's queue when the process sends that job. A process that runs jobs from another queue that also has a registered worker, and sends no jobs to that queue, passes the jobs' messages to that worker.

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
