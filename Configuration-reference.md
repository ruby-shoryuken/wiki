This page lists every public Shoryuken setting with its default and where to set it.

## How to read the tables

- **YAML**: the key in the configuration file. Shoryuken reads the file only when you pass it with `-C`, except for the `aws` section of `config/shoryuken.yml` (see [[Shoryuken options]]).
- **CLI**: the flag for `shoryuken start`; `shoryuken check` takes the same flags.
- **Ruby**: the setter or method to use in Ruby, for example in a Rails initializer: assign to a `=` setter or Hash key, call an `add_` method, append to a list, merge into a Hash, or pass a block.
- When the configuration file and the CLI set the same setting, the CLI value wins.

## Global settings

| Setting | Default | YAML | CLI | Ruby | Meaning | See |
| --- | --- | --- | --- | --- | --- | --- |
| `concurrency` | `25` | `concurrency` | `-c` | - | Processing threads per group | [[Shoryuken options]] |
| `delay` | `0.0` | `delay` | `-D` | - | Seconds to pause fetching from an empty queue | [[Shoryuken options]] |
| `timeout` | `25` | `timeout` | `-t` | - | Seconds to wait for busy workers on shutdown | [[Shoryuken options]] |
| `queues` | `[]` | `queues` | `-q` | `Shoryuken.add_queue` (after `add_group`) | Queues to fetch messages from, with optional weights | [[Shoryuken options]] |
| `groups` | none | `groups` | - | `Shoryuken.add_group` | Processing groups: queues with their own concurrency, delay and polling strategy | [[Processing Groups]] |
| `polling_strategy` | `WeightedRoundRobin` | `polling_strategy` | - | - | How a group chooses which queue to fetch from; the global value applies to the `default` group only (see [Group and queue settings](#group-and-queue-settings)) | [[Polling strategies]] |
| `thread_priority` | `-1` | `thread_priority` | - | `Shoryuken.thread_priority=` | Priority of the threads that run jobs: a hint - higher runs more often than lower; `-1` is below the main thread's `0`; YAML wins over a value set in an initializer | [[Shoryuken options]] |
| `aws` | `{}` | `aws` | - | `Shoryuken.options[:aws]` | Options passed to `Aws::SQS::Client.new` when `Shoryuken.sqs_client` is not set | [[Shoryuken options]] |
| `require` | none | `require` | `-r` | - | A file to require, or a directory of worker files to require | [[Shoryuken options]] |
| `logfile` | none (logs to STDOUT) | `logfile` | `-L` | - | Path of the log file | [[Logging]] |
| `pidfile` | none | `pidfile` | `-P` | - | Path of the file to write the process ID to | [[Shoryuken options]] |
| `daemon` | off | `daemon` | `-d` | - | Run in the background; needs a logfile | [[Shoryuken options]] |
| `verbose` | off (INFO level) | `verbose` | `-v` | - | Log at DEBUG level | [[Logging]] |
| config file | none | - | `-C` | - | The YAML configuration file to load | [[Shoryuken options]] |
| `rails` | off | no effect | `-R` | - | Load the Rails application before boot | [[Shoryuken options]] |

### Set in Ruby only

| Setting | Default | Ruby | Meaning | See |
| --- | --- | --- | --- | --- |
| `cache_visibility_timeout` | `false` | `Shoryuken.cache_visibility_timeout=` | Cache the queue's visibility timeout instead of re-reading it from SQS | [[Shoryuken options]] |
| `active_job_queue_name_prefixing` | `false` | `Shoryuken.active_job_queue_name_prefixing=` | Apply the ActiveJob `queue_name_prefix` to the queue names Shoryuken reads from | [[Shoryuken options]] |
| `fifo_message_deduplication` | `true` | `Shoryuken.fifo_message_deduplication=` | Generate a Message Deduplication ID for FIFO messages sent with `perform_async`, `send_message` or `send_messages`, and for ActiveJob enqueues when `active_job_fifo_message_deduplication` is `false` | [[FIFO Queues]] |
| `active_job_fifo_message_deduplication` | `true` | `Shoryuken.active_job_fifo_message_deduplication=` | Generate a Message Deduplication ID for ActiveJob enqueues to FIFO queues; with it `false`, `fifo_message_deduplication` still generates one unless it is `false` too | [[FIFO Queues]] |
| `enable_reloading` | `false` | `Shoryuken.enable_reloading=` | Run each job through `reloader`, for Rails code reloading in development | [[Enable hot reload for rails dev environment]] |
| `reloader` | a Proc that only calls the block | `Shoryuken.reloader=` | The wrapper run around each job when `enable_reloading` is on; `-R` replaces it with the Rails reloader | [[Enable hot reload for rails dev environment]] |
| `launcher_executor` | `nil` (own `Concurrent::CachedThreadPool`) | `Shoryuken.launcher_executor=` | Executor that runs the fetch loops and the workers | [[Shoryuken options]] |
| `worker_executor` | `Shoryuken::Worker::DefaultExecutor` | `Shoryuken.worker_executor=` | How `perform_async`, `perform_in` and `perform_at` deliver the job: the default sends it to SQS, `Shoryuken::Worker::InlineExecutor` runs the worker in-process | [[Shoryuken Inline adapter]] |
| `worker_registry` | a `Shoryuken::DefaultWorkerRegistry` instance | `Shoryuken.worker_registry=` | Finds the worker class that runs each message | [[Worker registry]] |
| `exception_handlers` | `[Shoryuken::DefaultExceptionHandler]` | `Shoryuken.exception_handlers` | Handlers called with the exception, queue and message when processing fails, except errors handled by `retry_intervals` backoff or `non_retryable_exceptions` | [[Shoryuken options]] |
| `sqs_client` | built from the `aws` options at first use | `Shoryuken.sqs_client=` | The SQS client | [[Configure the AWS Client]] |
| `sqs_client_receive_message_opts` | `{}` | `Shoryuken.sqs_client_receive_message_opts=` | Extra options for `receive_message` calls; the setter sets them for the `default` group (see [Group and queue settings](#group-and-queue-settings)) | [[Receive Message options]] |
| `logger` | STDOUT, `INFO` | `Shoryuken.logger=` | The logger | [[Logging]] |
| `default_worker_options` | the worker defaults below | `Shoryuken.default_worker_options` | Defaults for `shoryuken_options`; a worker takes a copy when its class calls `shoryuken_options`, so set them before workers load | [[Worker options]] |
| `server_middleware` | `Timing`, `NonRetryableException`, `ExponentialBackoffRetry`, `AutoDelete`, `AutoExtendVisibility`, plus `ActiveRecord` when `ActiveRecord::Base` is loaded | `Shoryuken.server_middleware` | Middleware chain around `perform` | [[Middleware]] |
| `client_middleware` | empty chain | `Shoryuken.client_middleware` | Middleware chain around sending messages | [[Middleware]] |
| `on(event)` | no handlers | `Shoryuken.on(:startup)` | Handlers for the lifecycle events: `startup`, `dispatch`, `utilization_update`, `quiet`, `shutdown`, `stopped`; the `utilization_update` payload carries a `sequence_number` that tells which event of a group is newer | [[Lifecycle Events]] |
| `on_start` / `on_stop` | none | `Shoryuken.on_start`, `Shoryuken.on_stop` | A single callback run at server start or stop | [[Lifecycle Events]] |

## Group and queue settings

| Setting | Default | YAML | Ruby | Meaning | See |
| --- | --- | --- | --- | --- | --- |
| `concurrency` | global `concurrency` | `groups.<name>.concurrency` | `Shoryuken.add_group(name, concurrency)` | Threads this group uses | [[Processing Groups]] |
| `delay` | global `delay` | `groups.<name>.delay` | `Shoryuken.add_group(name, delay:)` | Seconds this group pauses a queue after an empty fetch | [[Processing Groups]] |
| `polling_strategy` | global `polling_strategy` for the `default` group, else `WeightedRoundRobin` (see the note below) | `groups.<name>.polling_strategy` | `Shoryuken.add_group(name, polling_strategy:)` | How this group chooses which queue to fetch from | [[Processing Groups]] |
| `queues` | `[]` | `groups.<name>.queues` | `Shoryuken.add_queue(queue, weight, group)` | Queues this group fetches | [[Processing Groups]] |

- Top-level `queues` and `-q` go into a group named `default`; `Shoryuken.add_group('default')` uses the same name. Only that group falls back to the global `polling_strategy` and gets the receive options set with `Shoryuken.sqs_client_receive_message_opts=`. A `default` group under `groups:` in YAML is a different group: it falls back to `WeightedRoundRobin`, like a group with any other name, and does not get those receive options.
- A queue from YAML or the CLI gets weight 1 unless you give one: `[name, weight]` in YAML, `-q name,weight` on the CLI. A weight below 1 becomes 1. In Ruby, `Shoryuken.add_queue(queue, weight, group)` takes the weight as a required argument and adds to a group that must already exist: call `Shoryuken.add_group` first.
- Receive options apply per group or per queue: `Shoryuken.sqs_client_receive_message_opts[:group_name] = { ... }` (a Symbol for groups from YAML) or `['queue-name'] = { ... }`. A queue entry replaces the group entry; the two are not merged.

## Worker options

Worker options are set per worker class with `shoryuken_options`. There is no YAML key and no CLI flag. The defaults come from `Shoryuken.default_worker_options`, which takes String keys; its built-in value has no entry for `body_parser` and `non_retryable_exceptions`.

| Setting | Default | Meaning | See |
| --- | --- | --- | --- |
| `queue` | `'default'` | Queue or queues this worker processes | [[Worker options]] |
| `auto_delete` | `false` | Delete the message after it is processed without an exception | [[Worker options]] |
| `delete` | `false` | Alias of `auto_delete` | [[Worker options]] |
| `auto_visibility_timeout` | `false` | Extend the message's visibility timeout while the job runs; not for `batch: true` workers | [[Worker options]] |
| `retry_intervals` | `nil` | Retry intervals in seconds, for exponential backoff; not for `batch: true` workers | [[Worker options]] |
| `batch` | `false` | Process up to 10 messages per `perform` call | [[Worker options]] |
| `body_parser` | `:text` | How the message body is parsed before `perform` | [[Worker options]] |
| `non_retryable_exceptions` | `nil` | Exceptions for which Shoryuken deletes the message at once instead of retrying; not for `body_parser` errors | [[Worker options]] |

`shoryuken_options` does not apply to ActiveJob classes (see [[Worker options]]): the `:shoryuken` adapter (see [[Rails Integration Active Job]]) sends their jobs through `Shoryuken::ActiveJob::JobWrapper`, which sets `auto_delete: true` and `body_parser: :json`.
