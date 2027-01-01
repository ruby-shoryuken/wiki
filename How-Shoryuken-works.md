Shoryuken processes messages from Amazon SQS with one manager per processing group and a shared pool of worker threads.

## The running process

`shoryuken start` runs one launcher. Each processing group gets a manager of its own (see [[Processing Groups]]), with a fetcher and a polling strategy, and fetches only from the queues of that group. All managers post their work to the shared pool of worker threads. A processor is one of those threads while it runs one message, or one batch, for you: it finds your worker and calls its `perform`.

```text
shoryuken start
└── Launcher
    ├── Manager: group "default" ── strategy picks a queue, fetcher receives
    ├── Manager: group "bulk" ───── strategy picks a queue, fetcher receives
    └── Shared thread pool
        └── one processor per message or batch: worker → body → middleware chain → perform
```

`concurrency` (default 25) caps how many processors a group runs at once, each with one message or one batch. See [[concurrency|Shoryuken options#concurrency]].

## Fetching

Each group runs one dispatch loop: it makes one `ReceiveMessage` request at a time, for one queue. The polling strategy picks the next queue and learns how many messages each receive returned. A group with no free processor does not fetch: it waits for one to free up. See [[Polling strategies]] for how the next queue is picked, and for `delay` and pauses.

One receive returns at most the number of free processors, and at most 10 messages. `max_number_of_messages` in [[Receive Message options]] can lower that number. A FIFO queue without `batch` always receives one message at a time, so one receive never returns two messages of the same group (see [[FIFO Queues]]). A queue with a batch worker receives up to 10 messages whatever the number of free processors (see [[batch|Worker options#batch]]).

A failed receive is retried three times, after 1, 2 and 3 seconds. When the last retry fails, the group's manager stops. In the `shoryuken` CLI the process then shuts down gracefully and exits with status 1, so a process supervisor can restart it. See [[Health Checks]].

## Processing a message

Each message, or batch, takes one processor of its group until it ends. For each message the processor:

1. finds the worker: the `shoryuken_class` message attribute can name a registered worker directly, otherwise the worker registered for the queue (see [[Worker registry]]),
2. parses the message body with the worker's `body_parser`,
3. runs the server middleware chain,
4. calls `perform` on the worker inside the chain.

When no worker is found for a message, Shoryuken logs an error and does not delete it (see [[ERROR No worker found for queue]]). A body that does not parse fails before the chain runs, so no middleware runs for it.

The default chain runs Timing, NonRetryableException, ExponentialBackoffRetry, AutoDelete, AutoExtendVisibility, and ActiveRecord when ActiveRecord is loaded. See [[Middleware]] for what each one does and for adding your own.

## What happens to the message

SQS hides a message from other consumers for its visibility timeout: the queue's `VisibilityTimeout`, or the `visibility_timeout` in [[Receive Message options]] when one is set. The timeout starts when Shoryuken receives the message. After `perform` returns without raising, the message is deleted only when the worker has `auto_delete` on (default: off) or the worker deletes it itself. ActiveJob jobs always run with `auto_delete` on. A message that no one deletes comes back when its visibility timeout ends, and SQS delivers it again. See [[auto_delete|Worker options#auto_delete]].

### Keeping a long job hidden

With `auto_visibility_timeout` on, a timer resets the visibility timeout to its full value before it ends, so a long job keeps its message hidden while it runs. SQS caps the total at 12 hours from the receive: after that the message becomes visible whatever the extensions. The timer does not run for batch workers. For ActiveJob jobs the option belongs to `Shoryuken::ActiveJob::JobWrapper`, not to the job class. With `-R`, set `Shoryuken.default_worker_options` in `config/application.rb`. Shoryuken loads the wrapper before Rails initializers and `-r` files run, so a default set in either of them does not reach ActiveJob jobs (see [[auto_visibility_timeout|Worker options#auto_visibility_timeout]] and [[Best Practices]]).

### When the worker raises

When `perform` raises and the error leaves the middleware chain, Shoryuken does not delete the message. It runs the configured exception handlers, and the other messages of the group go on. SQS delivers the message again when its visibility timeout ends. See [[exception_handlers|Shoryuken options#exception_handlers]].

Some cases end inside the chain, so the exception handlers do not run:

- an error matching `non_retryable_exceptions` deletes the message at once,
- `retry_intervals` sets the message's visibility timeout to the next interval, so it comes back later; not for batch workers. When the backoff cannot be applied (the cases are listed under [[exception_handlers|Shoryuken options#exception_handlers]]), the error goes on and the handlers run,
- a server middleware added with `chain.add` that rescues the error, or an ActiveJob error that `retry_on` or `discard_on` handles: the chain ends normally, so `auto_delete` deletes the message when it is on (always on for ActiveJob jobs).

See [[retry_intervals|Worker options#retry_intervals]], [[non_retryable_exceptions|Worker options#non_retryable_exceptions]] and [[Retrying a message]].

### The dead-letter queue

SQS, not Shoryuken, moves a repeatedly failing message to a dead-letter queue, by the queue's redrive policy (`maxReceiveCount`). Without a redrive policy, a message that keeps failing is delivered again until its retention period ends. See [[Retrying a message]] and [[FIFO Queues|FIFO Queues#failures-and-dead-letter-queues]].

## Batch workers

A queue whose worker has `batch: true` is fetched and processed as a batch: one receive of up to 10 messages becomes one `perform(sqs_msgs, bodies)` call on one processor. When `perform` raises and the error leaves the chain, none of the messages is deleted, so all of them come back after the visibility timeout. An error matching `non_retryable_exceptions` deletes all of them at once. A queue with a batch worker can have only that worker: registering another worker for the queue raises `Shoryuken::Errors::InvalidWorkerRegistrationError`. See [[batch|Worker options#batch]].

## Shutdown

Shoryuken reacts to process signals (see [[Signals]]):

- `USR1`: graceful stop. Fetching stops, a receive in progress is awaited, and the process waits up to `timeout` (default 25 seconds) for busy workers, then exits.
- `TERM` or `INT`: hard shutdown. The same, without waiting for a receive in progress: that receive counts against `timeout` like a busy worker.
- `TSTP`: quiet. Fetching stops and the process stays up: busy workers run on without a limit, until `TERM`, `INT` or `USR1` stops the process.

In-flight messages:

- A message that Shoryuken has received but not started is made visible again at once when it stops, so another consumer can take it. For the messages of a receive that is still running when the signal arrives: `USR1` waits for that receive and still processes them, unless `TSTP` came first; `TSTP`, `TERM` and `INT` do not wait, and those messages are made visible again at once unless a worker has already taken one.
- A worker still busy when `timeout` ends is killed, and its message is made visible again at once. A killed worker that keeps running, for example inside a blocking call, holds its message hidden until the visibility timeout ends.

When Shoryuken fails to make a message visible again, the message stays in flight until its visibility timeout.

See [[Shutdown|Deployment#shutdown]] for `timeout` and the platform shutdown windows.
