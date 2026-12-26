## Design your workers to be idempotent

SQS provides [at-least-once message delivery](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues-at-least-once-delivery.html) by default, which means each job you published could end up being delivered more than once by SQS. Design your workers to be idempotent: they should be aware that the job might be worked on or already completed by another worker. Shoryuken cannot detect duplicate jobs, because different workers do not share knowledge across jobs.

If idempotency is not an option in your application, have a look at [FIFO queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-fifo-queues.html), they reduce the likelihood of duplicate jobs.

Some references on FIFO queues:

- [[FIFO Queues]]
- [Using Ruby and Amazon SQS FIFO Queues · Pablo Cantero](http://www.pablocantero.com/blog/2017/08/06/using-ruby-and-amazon-sqs-fifo-queues/)

## Keep the visibility timeout longer than your longest job

When a job runs longer than the message's [visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/AboutVT.html), SQS makes the message visible again while the first run is still busy, and Shoryuken runs it again in another thread. Each copy takes a thread and, with ActiveRecord, a database connection. When the database pool is smaller than [[concurrency|Shoryuken options#concurrency]], the threads can need more connections than the pool holds, and ActiveRecord raises `could not obtain a connection from the pool`: keep the pool at least as large as `concurrency`.

Shoryuken's [[Timing middleware|Middleware#built-in-middleware]] can log a warning when a job runs longer than the configured visibility timeout: the `visibility_timeout` in [[Receive Message options]] when one is set, else the queue's `VisibilityTimeout` attribute. A worker with [[auto_visibility_timeout|Worker options#auto_visibility_timeout]] on gets no warning, unless it is a batch worker.

To keep the message hidden while the job runs, either:

- set the visibility timeout above the worst-case run time of the job (the `visibility_timeout` in [[Receive Message options]] when you set one there for the queue or its group, else the queue's `VisibilityTimeout`), or
- enable [[auto_visibility_timeout|Worker options#auto_visibility_timeout]] in the worker's `shoryuken_options`, so that Shoryuken extends the timeout while the job runs. It does not apply to batch workers: for them, use the first fix. For ActiveJob jobs, if you start Shoryuken with `-R` (it loads the Rails app), set it through `Shoryuken.default_worker_options` in `config/application.rb`, not in the job class (see [[Default worker options|Worker options#default-worker-options]]).
