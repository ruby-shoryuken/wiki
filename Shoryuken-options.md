Shoryuken can be configured via CLI options, a YAML configuration file, or Ruby code.

```shell
shoryuken -q queue1 -L ./shoryuken.log -P ./shoryuken.pid
```

or via a configuration file:

```yaml
# config/shoryuken.yml
logfile: ./shoryuken.log
pidfile: ./shoryuken.pid
queues:
  - queue1
```

When using a configuration file, you must pass it via CLI `shoryuken -C config/shoryuken.yml`, otherwise Shoryuken will not use it. Exception: when Ruby code sets neither the `aws` options nor the SQS client, the `aws` section is still read from `config/shoryuken.yml` even without `-C` (see [aws](#aws)). When the configuration file and the CLI set the same option, the CLI value wins.

Some options available in the configuration file are not available in the CLI (for example `groups` and `aws`).

## CLI options

| Option | Description |
| -------- | ------------- |
| `-C, --config FILE` | Path to the YAML configuration file |
| `-R, --rails` | Load the Rails application |
| `-r, --require PATH` | Dir or path of the workers |
| `-q, --queues QUEUE[,WEIGHT] ...` | Queues to process, with optional weights. A repeated `-q` adds to the list |
| `-c, --concurrency INT` | Processor threads to use |
| `-t, --timeout INT` | Hard shutdown timeout in seconds |
| `-D, --delay SECONDS` | Seconds to pause fetching from an empty queue |
| `-L, --logfile FILE` | Path to the log file |
| `-P, --pidfile FILE` | Path to the PID file |
| `-d, --daemon` | Daemonize the process. Needs a log file, from `-L` or `logfile` in the configuration file (see [Daemon mode](#daemon-mode)) |
| `-v, --verbose` | Print more verbose output (debug log level) |

Examples:

```shell
# Rails with a config file
shoryuken -R -C config/shoryuken.yml

# Several queues with weights
shoryuken -R -q critical,3 default,2 low,1

# The same queues with a repeated -q: each -q adds to the list
shoryuken -R -q critical,3 -q default,2 -q low,1

# Daemonize with a log file and a PID file
shoryuken -R -C config/shoryuken.yml -d -L log/shoryuken.log -P tmp/pids/shoryuken.pid
```

To list all CLI options: `shoryuken help start`.

An unknown command, an unknown option or an extra argument prints an error, and `shoryuken` exits with status 1. This applies to `start`, `check`, `version` and the [[Shoryuken SQS CLI]] commands:

| Input | Error |
| ------- | ------- |
| `shoryuken bogus` | `Could not find command "bogus"` |
| `shoryuken start --bogus` | `Unknown switches "--bogus"` |
| `shoryuken start extra` | `ERROR: "shoryuken start" was called with arguments ["extra"]` |

## Check the configuration

`shoryuken check` validates the configuration, the queues and the workers without starting to process. It takes the same CLI options as `start`:

```shell
shoryuken check -R -C config/shoryuken.yml
```

It loads the Rails application (with `-R`), the configuration file and the CLI options, validates the options, requires the workers and checks that each queue exists in SQS. Because it calls SQS for each queue, it needs the same AWS credentials, region and access as `start`.

- When the setup is valid, it prints `Configuration OK` and exits with status 0.
- On a failure below, it prints `[FAIL]` followed by the problem to stderr, without a backtrace, and exits with status 1. Invalid option values print one `[FAIL] <key path> <message>` line for each invalid option, for example `[FAIL] concurrency needs to be an Integer greater than 0`. When stderr is a terminal, the `[FAIL]` line is red, unless `NO_COLOR` is set (not empty) or `TERM` is `dumb`.
- On any other error, for example a `NameError` in a worker file, it prints the Ruby error with its backtrace and exits with status 1.

It fails with `[FAIL]` on:

- A missing or malformed configuration file
- An invalid option value (see [Option validation](#option-validation))
- Daemon mode (`-d` or `daemon: true`) without a log file (`-L` or `logfile`)
- A `-r` path that does not exist
- A `polling_strategy` that is not a polling strategy: a name that resolves to no class, or a name or class that Shoryuken cannot build or run as one (see [[Polling strategies]]). Its key path is `polling_strategy`, or `groups.<name>.polling_strategy` for a group from the configuration file or added with `Shoryuken.add_group`; its message is `needs to be WeightedRoundRobin, StrictPriority or the name of a defined polling strategy class`. The global `polling_strategy` is checked when `queues` is set, or when `Shoryuken.add_group('default')` added the `default` group without a `polling_strategy` of its own
- A key of `Shoryuken.default_worker_options` that is not a known worker option, whatever its class: `Shoryuken.default_worker_options.<key> is not a known worker option`
- A non-String key of `Shoryuken.default_worker_options` whose name is a known worker option: `Shoryuken.default_worker_options takes String keys only: use '<key>' instead of the <class> key`
- An unknown key passed to `shoryuken_options`, or an unsupported `body_parser` value even when it comes from `Shoryuken.default_worker_options` (see [[Worker options]])
- A queue that does not exist
- Missing AWS credentials or region
- No queues: `No queues supplied`
- A queue without a worker: `No worker supplied for <queue>`, one line for each queue. When ActiveJob is loaded, queues without a worker are not reported
- A worker of a configured queue whose `perform` cannot be called as `perform(sqs_msg, body)` (a [[batch|Worker options#batch]] worker: `perform(sqs_msgs, bodies)`), one line for each worker. A parent class without `perform` is not checked when a subclass calls `shoryuken_options` for the same queue after it (see [[Worker registry]]):
    - `<Worker>#perform must accept (sqs_msg, body); it takes (<parameters>)` for a wrong signature
    - `<Worker> must define perform(sqs_msg, body)` for a missing or non-public `perform`, also one that works only through `method_missing`

On `start`, the last three are only log warnings.

With `-R`, it also logs the ActiveRecord connection pool warning from [concurrency](#concurrency) when the sum of all group concurrencies is larger than the pool. It is a log warning only: it does not change the exit status of `check`.

To list its options: `shoryuken help check`.

### Daemon mode

In daemon mode (`-d` or `daemon: true`), `shoryuken start` checks the option values, and that a log file is set (`-L` or `logfile`), before it forks. Without `-r` or `require` in the configuration file, it also loads the queues and workers before the fork, so a queue that does not exist or a `polling_strategy` that is not a polling strategy fails there too. On such a failure, it prints `[FAIL] <message> (<error class>)` to stderr and exits with status 1. A queue that does not exist is the exception: it prints one `[FAIL] The specified queue(s) <names> do not exist.` line, without the class name. Invalid option values print one `[FAIL] <key path> <message> (<error class>)` line for each invalid option.

With `-r` or `require`, the queues and workers load after the fork: the `shoryuken start` command exits with status 0, and their errors go only to the log file.

## Option validation

When `shoryuken start` or `shoryuken check` loads its options, it checks the merged result of the configuration file and the CLI options, before it loads queues and workers. With `-R`, it also checks the options that Rails initializers set. It does not check options set in a `-r` file (the file loads after the check), values passed to `Shoryuken.add_group` other than `polling_strategy`, or queues added with `Shoryuken.add_queue`. After it requires the workers, it checks the `polling_strategy` of each group, and the global one when `queues` is set or when `Shoryuken.add_group('default')` added the `default` group without a `polling_strategy` of its own, also when set in a `-r` file or passed to `add_group` (see [Check the configuration](#check-the-configuration)).

An invalid value raises `Shoryuken::Errors::InvalidConfigurationError`, and the process stops before it processes messages. `shoryuken start` prints it to stderr, without a backtrace, as one `[FAIL] <key path> <message> (<error class>)` line for each invalid option, and exits with status 1. Inside a group, the key path is `groups.<name>.<key>`, for example `groups.critical.concurrency`.

| Option | Valid values |
| -------- | -------------- |
| `concurrency` | An Integer greater than 0. In a group, also `nil`, which uses the global value |
| `delay` | `nil` or a number greater than or equal to 0. A numeric String such as `"2.5"` also works |
| `timeout` | `nil` or a number greater than or equal to 0 |
| `polling_strategy` | `nil`, a String or a Class |
| `queues` | `nil` or an Array of entries. An entry is a name, or an Array of a name and an optional weight. A name is a non-empty String or Symbol. A weight is `nil`, a number or a numeric String such as `"2"` (the CLI `-q queue1,2` gives one) |
| `groups` | `nil`, a Hash or an Array of `[name, options]` pairs. Each group must be a Hash |
| `thread_priority` | An Integer |
| `aws`, `lifecycle_events` | A Hash |
| `config_file` | `nil`, a String or a Pathname |
| `require`, `logfile`, `pidfile` | `nil` or a String |
| `daemon`, `rails`, `verbose` | `nil` or a boolean |

In a group, Shoryuken knows only `concurrency`, `delay`, `polling_strategy` and `queues`. Other group keys get one of the unknown-key warnings below.

An unknown key, global or in a group, is not rejected. Shoryuken logs a warning, for example `Unknown option 'concurency' is ignored; check it for a typo`. So keys of your own in the options keep working.

A key that names one of the five settings listed under [Options set in Ruby](#options-set-in-ruby) gets a warning naming its Ruby setter instead, for example `Option 'cache_visibility_timeout' is ignored; set it in Ruby with Shoryuken.cache_visibility_timeout = ...`. Inside a group, the warning names the group key and the global setter: `Option 'groups.custom.enable_reloading' is ignored; set it in Ruby with Shoryuken.enable_reloading = ...`. It is only a warning: `start` runs and `check` passes.

For what to check before you upgrade, see [[Global option validation|Upgrading to 8.0#global-option-validation]].

## Configuration file options

### concurrency

Default: `25`

Concurrency is the number of threads available for processing messages at a time. Be careful with changing this value, otherwise, you could crush your machine with I/O.

*Note:* When accessing databases (`ActiveRecord`) or other resources with `pool` support in your workers, make sure to set the pool size to the same value or higher than the concurrency set in Shoryuken. With [[Processing Groups]], use the sum of all group concurrencies.

```yaml
concurrency: <%= ENV.fetch('YOUR_CONCURRENCY', 25) %>
```

For ActiveRecord, the pool size is set in `config/database.yml`. The Rails 8.1 generator writes it as `max_connections`, older generators write `pool`, and Rails 8.1 still reads `pool` when `max_connections` is not set. A new Rails app sets it to `ENV.fetch("RAILS_MAX_THREADS") { 5 }`, so the pool holds 5 connections unless `RAILS_MAX_THREADS` is set, while Shoryuken's default `concurrency` is 25. Raise the key your file already has and do not add the other one: when `pool` and `max_connections` are set to different values, Rails stops at boot with an error such as `Ambiguous configuration: 'pool' (25) and 'max_connections' (5) are set to different values`.

With `-R`, `shoryuken start` and `shoryuken check` log a warning when the sum of all group concurrencies is larger than the ActiveRecord pool, for example `Total concurrency 25 is larger than the ActiveRecord connection pool size 5, so jobs that use the database can fail with ActiveRecord::ConnectionTimeoutError. Set max_connections (pool before Rails 8.1) in config/database.yml to at least 25, for example through RAILS_MAX_THREADS, or lower the concurrency`. Both commands read the pool size without connecting to the database. When they cannot read it, for example without `config/database.yml`, they skip the check.

### thread_priority

Default: `-1`

The priority of the threads that run jobs: a hint - higher runs more often than lower; `-1` is below the main thread's `0`. Shoryuken gives a worker thread this priority while it processes a message and restores its original priority afterwards. There is no CLI flag for it.

```yaml
thread_priority: 0
```

It can also be set in Ruby:

```ruby
Shoryuken.thread_priority = 0
```

The configuration file wins over a value set in a Rails initializer. An initializer's value applies when the file has no `thread_priority` key. A value set in a `-r` file wins over the file: that file loads after validation, so its value is not checked. A value from the file or an initializer must be an Integer, or `shoryuken check` and `shoryuken start` fail (see [Option validation](#option-validation)).

### timeout

Default: `25`

The number of seconds Shoryuken waits for busy workers on shutdown. Workers that do not finish within this time are killed. See [[Signals]].

```yaml
timeout: 8
```

### delay

Default: `0`

Delay is the number of seconds to pause fetching from an empty queue.

Given this configuration:

```yaml
delay: 25
queues:
  - queue1
  - queue2
```

If Shoryuken tries to fetch messages from `queue1` and it has no messages, Shoryuken will pause fetching from `queue1` for 25 seconds. A FIFO queue can come back sooner: its pause ends when a message it returned before the pause finishes processing.

Usually having a delay is more cost-efficient, but if you want to consume messages as soon as they get in the queue, keep `delay: 0` (default value) to stop pausing empty queues. With `WeightedRoundRobin`, an empty fetch drops the queue weight back to 1, also with `delay: 0` (see [[Polling strategies]]).

[Check the AWS SQS pricing page for more information](https://aws.amazon.com/sqs/pricing/).

### queues

A single Shoryuken process can consume messages from multiple queues. You can define your queues as follows:

```yaml
queues:
  - queue1
  - queue2
```

You can also configure the queue URLs instead of names.

```yaml
queues:
  - https://sqs.eu-west-1.amazonaws.com/1111111111/queue1
  - https://sqs.us-east-1.amazonaws.com/2222222222/queue2
```

Or ARN.

```yaml
queues:
  - arn:aws:sqs:us-east-1:123456789012:queue1
  - arn:aws:sqs:us-east-1:123456789012:queue2
```

#### Load balancing

Supposing you have `queue1`, which you would like to fetch messages twice as much as `queue2`, you can configure that as follows:

```yaml
queues:
  - [queue1, 8]
  - [queue2, 4]
  - [queue3, 1]
```

Each weight starts at 1 and grows by 1 after every fetch that returns messages, up to the configured weight. Once all queues keep returning messages, Shoryuken fetches messages in cycles of `queue1` 8 times, then `queue2` 4 times, then `queue3` once, then repeats. A fetch that returns no messages pauses that queue, and it comes back with weight 1. For the fetch order step by step, see [[Polling strategies]].

*Note:* Each fetch can fetch up to 10 messages at a time (SQS limitation). The fetch size will also depend on the available workers at the time of the fetch.

### groups

Processing groups give a set of queues its own concurrency, delay and polling strategy:

```yaml
groups:
  critical:
    concurrency: 10
    delay: 0
    queues:
      - [payments, 1]
  default:
    concurrency: 25
    delay: 5
    polling_strategy: StrictPriority
    queues:
      - [emails, 2]
      - [reports, 1]
```

See [[Processing Groups]].

### logfile and pidfile

```yaml
logfile: log/shoryuken.log
pidfile: tmp/pids/shoryuken.pid
```

When the process exits, it deletes the pidfile if the file still holds its process ID. A pidfile that a restarted process has written is kept. After a `KILL`, the file stays.

### aws

Options under `aws` are passed to `Aws::SQS::Client.new` when Shoryuken builds its SQS client, that is when `Shoryuken.sqs_client` is not set:

```yaml
aws:
  region: us-east-1
```

A key set here wins over the AWS SDK settings, such as `AWS_REGION`, `AWS_ENDPOINT_URL_SQS` or `~/.aws/config`. Retry options such as `retry_mode` and `max_attempts` go here too; see [[Retries of the AWS SDK|Configure the AWS Client#retries-of-the-aws-sdk]].

The Shoryuken process started with `-C` reads the section from that file. In a process that loads no file with `-C`, Ruby code can set the same options instead, for example `Shoryuken.options[:aws] = { region: 'us-east-1' }` in an initializer. With `-C`, an `aws` section in the file replaces that value, because the file is read after the Rails initializers run. A process that loads no file with `-C` and does not set `Shoryuken.options[:aws]` reads the section from `config/shoryuken.yml` under the Rails root, else under the current directory, when that file exists. This covers a process that enqueues messages without running `shoryuken` (`perform_async`, `perform_in` and `perform_at` of a worker, the ActiveJob adapters) and `shoryuken sqs` (see [[Shoryuken SQS CLI]]). Both also evaluate the ERB of that file, so do not run them in a directory you do not trust.

When that `config/shoryuken.yml` cannot be read, Shoryuken logs a warning and builds the client with the AWS SDK settings alone. Examples: ERB that needs Rails in a process without Rails (such as `<%= Rails.env %>` in `shoryuken sqs`), invalid YAML, or an `aws` value that is not a mapping. The warning is `Could not read the aws section of <path>, ignoring it: <error class>: <message>`, or `The aws section of <path> is not a mapping, ignoring it`.

Prefer IAM roles over access keys. See [[Configure the AWS Client]].

### ERB

The configuration file is evaluated with ERB. With `-R`, Rails is loaded before the file is read, so you can use `Rails.env` and `Rails.root`:

```yaml
concurrency: <%= ENV.fetch('SHORYUKEN_CONCURRENCY', 25) %>
queues:
  - <%= "#{Rails.env}_default" %>
```

## Options set in Ruby

These options have no CLI flag or YAML key. Set them in an initializer (for example `config/initializers/shoryuken.rb`).

`cache_visibility_timeout`, `active_job_queue_name_prefixing`, `fifo_message_deduplication`, `active_job_fifo_message_deduplication` and `enable_reloading` are separate accessors: the configuration file is merged into `Shoryuken.options`, and Shoryuken never reads these settings from there. A configuration file key with one of these names is ignored with a warning naming its Ruby setter, for example `Option 'cache_visibility_timeout' is ignored; set it in Ruby with Shoryuken.cache_visibility_timeout = ...`. Any other unknown key gets the typo warning (see [Option validation](#option-validation)).

### cache_visibility_timeout

By default, Shoryuken will make requests against SQS for getting the updated queue visibility timeout, so if you change the visibility timeout in SQS, Shoryuken will automatically update it.

If you want to reduce the number of requests against SQS (therefore reducing your quota usage), you can disable this behavior by:

```ruby
Shoryuken.cache_visibility_timeout = true
```

With `cache_visibility_timeout` enabled, every time you change the visibility timeout in SQS, you will need to restart Shoryuken, otherwise, it will not get updated.

### active_job_queue_name_prefixing

Default: `false`

Set it to `true` to apply the ActiveJob `queue_name_prefix` to the queue names Shoryuken reads from. A queue given as a URL (with any scheme, such as the `http://` URLs of ElasticMQ and LocalStack) or an ARN is used as given, without the prefix. See [[Rails Integration Active Job]].

```ruby
Shoryuken.active_job_queue_name_prefixing = true
```

### fifo_message_deduplication and active_job_fifo_message_deduplication

Default: `true`

Control whether Shoryuken generates a Message Deduplication ID for messages sent to FIFO queues. See [[FIFO Queues]].

```ruby
Shoryuken.fifo_message_deduplication = false
Shoryuken.active_job_fifo_message_deduplication = false
```

### launcher_executor

Default: `nil`

The executor that runs the workers and, for each processing group, the loop that fetches messages and hands them to the workers. With `nil`, Shoryuken uses its own `Concurrent::CachedThreadPool`. It does not have to be a concurrent-ruby executor (see [[launcher_executor accepts any executor|Upgrading to 8.0#launcher_executor-accepts-any-executor]]). Any object with these methods works:

- `post { ... }` runs the block on another thread and returns without waiting for it. To reject the block, it raises `Concurrent::RejectedExecutionError`. When it rejects a worker's block, Shoryuken makes the message visible again. When Shoryuken fails to make the message visible again, the message stays in flight until its visibility timeout. When it rejects a fetch loop's block, the processing group stops fetching messages. An executor that runs the block in the calling thread overflows the stack, because each fetch posts the next fetch from inside its block.
- `running?` returns `false` once the executor is shut down.
- `shutdown` stops accepting new blocks and lets the posted ones finish.
- `wait_for_termination(timeout)` waits up to `timeout` seconds (`nil`: no limit) for the posted blocks to finish and returns `true` when they did.
- `kill` stops the posted blocks that did not finish in time.

When Shoryuken stops, it calls `shutdown`, then `kill` if `wait_for_termination` with the [`timeout`](#timeout) value returns `false`.

These parts of Shoryuken do not run on this executor:

- The start of each processing group's fetch loop. A `Concurrent::Future` on concurrent-ruby's global I/O executor posts the first fetch to this executor. The fetch loop then runs on this executor.
- With [[auto_visibility_timeout|Worker options#auto_visibility_timeout]], the timer that extends a message's visibility timeout. Shoryuken creates a thread for it, one for each message.

```ruby
Shoryuken.launcher_executor = MyExecutor.new
```

### Server and client configuration

`configure_server` runs only in the Shoryuken process. `configure_client` runs only outside it (for example in a web process that enqueues jobs). `Shoryuken.configure` runs in every process, the Shoryuken process included. Use it for settings that both the server and the processes that send messages need, such as client middleware that must also run when a job sends a message.

```ruby
Shoryuken.configure_server do |config|
  config.server_middleware do |chain|
    chain.add MyMiddleware
  end

  config.on(:startup) { Shoryuken.logger.info 'Starting' }
  config.on(:shutdown) { Shoryuken.logger.info 'Stopping' }
end

Shoryuken.configure_client do |config|
  config.sqs_client = Aws::SQS::Client.new(region: 'us-east-1')
end

Shoryuken.configure do |config|
  config.client_middleware do |chain|
    chain.add MyClientMiddleware
  end
end
```

See [[Middleware]] and [[Lifecycle Events]].

### exception_handlers

Each handler is called with the exception, the queue name and the SQS message when an error is raised while Shoryuken processes a message: always for an error of the body parser, and for an error of the server middleware or `perform` when no server middleware handles it (see [[Middleware]]). For a [[batch|Worker options#batch]] worker, the SQS message is an Array of the messages of the batch. The default list holds `Shoryuken::DefaultExceptionHandler`, which logs the error. A failed read of the queue's visibility timeout does not reach the handlers: Shoryuken rescues `Aws::SQS::Errors::ServiceError` and `Seahorse::Client::NetworkingError` from that read and logs a warning (see the [[Timing middleware|Middleware#built-in-middleware]]).

Some errors that a worker raises are handled by a server middleware, so the handlers are not called for them:

- A failure that [[retry_intervals|Worker options#retry_intervals]] retries with backoff. Shoryuken logs `Message <id> will attempt retry due to error: <message>` at WARN level and the backtrace at DEBUG level.
- An error that [[non_retryable_exceptions|Worker options#non_retryable_exceptions]] matches: a listed exception class, or a lambda that returns `true` for it. Shoryuken logs a warning and deletes the message.

With `retry_intervals` set, the handlers are still called when the message is not retried with backoff: the interval for the attempt is `nil` or `false` (for example, a lambda that returns `nil`), the `retry_intervals` lambda itself raises, Shoryuken cannot change the message's visibility timeout, or the worker is a batch worker (backoff does not apply to batches).

Shoryuken parses the message body before the server middleware chain runs, so no server middleware handles an error of the body parser (`non_retryable_exceptions` and `retry_intervals` included). In a batch worker, one body that fails to parse fails every message of the batch. See [[body_parser|Worker options#body_parser]].

Shoryuken calls the handlers in list order. When a handler raises a `StandardError`, Shoryuken logs `Exception handler <name> failed: <error class>: <message>` at ERROR level and calls the remaining handlers. `<name>` is the module name or the Proc location (its `inspect`), otherwise the handler's class name. After all the handlers run, Shoryuken re-raises the error the handlers received, not the raising handler's error, so the message is not deleted. An error from a handler that is not a `StandardError` (for example `Interrupt` or `SystemExit`) is not rescued: it propagates and the remaining handlers do not run. In the `Exception handler <name> failed:` line and in the `Message <id> will attempt retry due to error:` line above, `<message>` has its control characters escaped (a newline shows as `\n`) and text longer than 200 characters cut to 200 and marked with `...`.

```ruby
Shoryuken.configure_server do |config|
  config.exception_handlers << ->(exception, queue, sqs_msg) do
    # report to your error tracker of choice
  end
end
```

### Adding groups and queues in code

```ruby
Shoryuken.add_group('critical', 10)
Shoryuken.add_queue('payments', 1, 'critical')
```

`add_group` also takes `delay:` and `polling_strategy:` keyword arguments.
