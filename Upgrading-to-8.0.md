This guide covers the breaking changes and other changes introduced in Shoryuken 8.0.

## Ruby and Rails version requirements

### Minimum Ruby version: 3.3.0

**Breaking:** Shoryuken 8.0 requires Ruby 3.3.0 or higher ([#1068](https://github.com/ruby-shoryuken/shoryuken/pull/1068)). Ruby 3.2 reached end-of-life (March 2026) and is no longer supported.

**Supported Ruby versions:**

- Ruby 3.3
- Ruby 3.4
- Ruby 4.0

**Action Required:** If you are using Ruby 3.2, you must upgrade Ruby or remain on Shoryuken 7.0.x.

### Minimum Rails version: 8.0

**Breaking:** Shoryuken 8.0 requires Rails 8.0 or higher ([#1160](https://github.com/ruby-shoryuken/shoryuken/pull/1160)). Rails 7.2 reached end-of-life (August 2026) and is no longer supported.

**Supported Rails versions:**

- Rails 8.0
- Rails 8.1

**Action Required:** If you are using Rails 7.2, you must upgrade Rails or remain on Shoryuken 7.0.x.

## Breaking changes

### The configuration file wins over a thread_priority set in an initializer

**Breaking:** `Shoryuken.thread_priority=` now sets the `thread_priority` option ([#1321](https://github.com/ruby-shoryuken/shoryuken/pull/1321)), so a `thread_priority` value in the configuration file wins over one set in a Rails initializer, as it does for every other option. An initializer's value still applies when the file has no `thread_priority` key. A value set in a `-r` file wins over the file: `-r` files load after validation and are not checked. `shoryuken check` and `shoryuken start` now exit with status 1 when the value is not an Integer after the configuration file is read (for example `'high'`, `nil` or `1.5` set in an initializer): `check` prints `[FAIL] thread_priority needs to be an Integer`, `start` prints the same line with ` (Shoryuken::Errors::InvalidConfigurationError)` at the end, and `Shoryuken::EnvironmentLoader#load`, which `load_for_rails_console` calls, raises `Shoryuken::Errors::InvalidConfigurationError` where it used to load. Options set in a `-r` file, and the options of a process that starts its own `Shoryuken::Launcher` without `Shoryuken::EnvironmentLoader#load`, are not checked: a `nil` there now fails every message. On 7.0.0 to 7.0.4 the setter stored the value apart from the options, so an initializer's value won over the configuration file and a `nil` fell back to the file or default value; a non-Integer started and then failed every message or ran with a different value, and `shoryuken check` did not exist.

**Action Required:** To keep a value set in Ruby, remove the `thread_priority` key from the configuration file. Make the value an Integer. See [[thread_priority|Shoryuken options#thread_priority]].

### Default shutdown timeout is 25 s

**Breaking:** The default shutdown `timeout` is 25 seconds instead of 8 ([#1310](https://github.com/ruby-shoryuken/shoryuken/pull/1310)). Heroku, Kubernetes, ECS and Render wait 30 seconds after SIGTERM before they kill the process, so the old default cut busy workers off 22 seconds before the platform deadline. With [[Long Polling]] and the default `timeout`, an idle process can take up to the long poll wait (20 s at most) to stop on `TERM`; it was at most 8 s.

**Action Required:** A platform that waits less than 30 s after SIGTERM can kill the process before the 25 s are up: set a lower `timeout` there, for example `timeout: 8` for plain `docker stop` (10 s window) or `timeout: 3` for Fly.io (5 s window). A deploy script that sends `TERM`, waits and then starts a new process must wait more than 1 second above `timeout`, so the old process stops before the new one starts: the scripts in [[AWS Beanstalk Config]] now wait 30 s. See [[Shutdown|Deployment#shutdown]].

### Shoryuken.enable_reloading replaced by enable_reloading?

**Breaking:** `Shoryuken.enable_reloading` was replaced with the `Shoryuken.enable_reloading?` reader ([#1304](https://github.com/ruby-shoryuken/shoryuken/pull/1304)). `Shoryuken.enable_reloading` now raises `NoMethodError`. `Shoryuken.enable_reloading = true` still enables code reloading, and `config.enable_reloading` inside a `Shoryuken.configure_server` or `Shoryuken.configure_client` block still works.

**Action Required:** Read the setting with `Shoryuken.enable_reloading?`.

### A repeated -q appends to the queue list

**Breaking:** A repeated `-q`/`--queues` now appends to the queue list instead of replacing it ([#1288](https://github.com/ruby-shoryuken/shoryuken/pull/1288)). `shoryuken start -q a -q b` processes the queues of every `-q`, `-q a b -q c` processes all three queues, and `-q a,3 -q b,1` keeps the weight of every `-q`. A queue named in more than one `-q` gets the sum of its weights: `-q a,3 -q a,1` gives `a` weight 4. On 7.0.0 to 7.0.4 only the queues of the last `-q` counted: the earlier ones were dropped and their messages stayed in SQS, and `-q a,3 -q a,1` gave `a` weight 1. `shoryuken start` exits with status 1 when a queue of an earlier `-q` does not exist; on 7.0.0 to 7.0.4 it booted and processed only the queues of the last `-q`. In daemon mode with `-r` or `require` the queues load after the fork, so a command with a missing queue exits with status 0 and the daemon stops with the error in its log file (see [Daemon mode checks](#daemon-mode-checks)).

**Action Required:** In a command that repeats `-q`, remove the queues it must not process and make sure the queues that stay exist. Give each queue a single entry: a queue named in two `-q`s gets the summed weight. A command that uses `-q` once is unchanged.

### TSTP quiets instead of a graceful stop

**Breaking:** `TSTP` now quiets `shoryuken start` instead of doing a graceful stop ([#1285](https://github.com/ruby-shoryuken/shoryuken/pull/1285)). It stops fetching from SQS and keeps the process and its busy workers running until `TERM`, `INT` or `USR1` stops it. On 7.0.0 to 7.0.4 `TSTP` ran the full graceful stop but did not exit. Now:

- `TSTP` fires only the `quiet` event. The `on_stop` block and the `shutdown` and `stopped` events, which ran on `TSTP`, run on the signal that follows; `quiet` does not fire again.
- A `TERM`, `INT` or `USR1` handled before the quiet has begun, for example one sent together with `TSTP`, stops the process as it does without a `TSTP`; `TERM` and `INT` then fire no `quiet` event.
- Busy workers run on without a limit. The stop killed them after `timeout` on 7.0.3 and 7.0.4, and waited for them without a limit on 7.0.0 to 7.0.2.
- Messages returned by a receive in progress when `TSTP` arrives are made visible again at once; they were processed. When Shoryuken fails to make a message visible again, the message stays in flight until its visibility timeout.
- `Shoryuken.healthy?` stays `true` after `TSTP`; it was `false`.
- The ActiveJob adapters' `stopping?` stays `false` after `TSTP`, so a continuable job runs on; it stopped at its next checkpoint.
- `Launcher#quiet` (new) does the same in a process that runs its own launcher.

**Action Required:** To stop the workers, send `USR1` (a graceful stop, then exit) in place of `TSTP`. Code that must run on `TSTP` goes in a `quiet` handler, not in `shutdown`, `stopped` or `on_stop`. See [[Signals]].

### Default worker options require String keys

**Breaking:** `shoryuken check` (new in 8.0) and `shoryuken start` fail for a key of `Shoryuken.default_worker_options` that is not a String ([#1250](https://github.com/ruby-shoryuken/shoryuken/pull/1250)). Workers read these options with String keys, so on 7.0.0 to 7.0.4 a Symbol key was ignored without a warning: `Shoryuken.default_worker_options = { auto_delete: true }` and `Shoryuken.default_worker_options[:auto_delete] = true` had no effect. `check` prints `[FAIL] Shoryuken.default_worker_options takes String keys only: use 'auto_delete' instead of the Symbol key` and exits with status 1, and `Shoryuken::EnvironmentLoader.load_for_rails_console` raises `Shoryuken::Errors::InvalidConfigurationError`. `shoryuken start -d` exits with status 1 without `-r` or `require` in the configuration file; with `-r` or `require` the daemon logs the `[FAIL]` line to its logfile and stops while the launching command exits with status 0. Keys written after the CLI has booted, or in a process that runs neither `check` nor `start`, are not checked.

**Action Required:** Use String keys: `Shoryuken.default_worker_options = { 'auto_delete' => true }`. See [[Default worker options|Worker options#default-worker-options]].

### Unknown keys in default worker options raise

**Breaking:** `shoryuken check` and `shoryuken start` fail for a key of `Shoryuken.default_worker_options` that is not a worker option ([#1309](https://github.com/ruby-shoryuken/shoryuken/pull/1309)). Workers read these options with String keys, so on 7.0.0 to 7.0.4 a mistyped key such as `Shoryuken.default_worker_options['auto_delte'] = true` was ignored without a warning and had no effect. `check` prints `[FAIL] Shoryuken.default_worker_options.auto_delte is not a known worker option`, one line per bad key, and exits with status 1, and `Shoryuken::EnvironmentLoader.load_for_rails_console` raises `Shoryuken::Errors::InvalidConfigurationError`. `shoryuken start -d` exits with status 1 without `-r` or `require` in the configuration file; with `-r` or `require` the daemon logs the `[FAIL]` line to its logfile and stops while the launching command exits with status 0. Keys written after the CLI has booted, or in a process that runs neither `check` nor `start`, are not checked.

**Action Required:** Remove or fix the unknown keys in `Shoryuken.default_worker_options` before you upgrade. See [[Default worker options|Worker options#default-worker-options]].

### CLI rebuilt on OptionParser

**Breaking:** The `shoryuken` CLI is built on the stdlib `OptionParser`; the `thor` dependency is gone ([#1166](https://github.com/ruby-shoryuken/shoryuken/pull/1166)). Commands and their prefixes, option names, short aliases and clusters, defaults and value parsing stay the same, except for these differences and for a repeated `-q`/`--queues` (see [A repeated -q appends to the queue list](#a-repeated--q-appends-to-the-queue-list)):

- Help (`help`, `-h`, `--help`) lists the options with `--[no-]flag` and without Thor's brackets.
- `-h` and `--help` after a command print its help: on 7.0.0 to 7.0.4 `shoryuken start -h` failed with `ERROR: "shoryuken start" was called with arguments ["-h"]` and exit status 0.
- The `tree` command that Thor added is gone.
- `-D N` as the first argument runs `start` with that delay; Thor took a leading `-D` for `help`.
- An argument after `--` is never an option value: Thor gave it to an option left without one, so `start -q a -- b` processed the queues `a` and `b` and `start -L -- x` logged to `x`.
- An argument after `--` that starts with `-` is now an argument: on 7.0.0 to 7.0.4 Thor split a name of `-` plus only letters into switches when one of its letters was a short option of the command, and read a name that is itself an option as that option, so `shoryuken sqs purge -- -queue` printed `ERROR: "shoryuken sqs purge" was called with arguments ["-q", "-u", "-u"]` and exited with status 0 without purging anything, because the `e` of `-queue` is the `-e` endpoint option.

Exit statuses change for command-line errors and for `sqs` options before the command; the message for an unknown option changes too. See [Unknown command, option or argument exits 1](#unknown-command-option-or-argument-exits-1) and [sqs options must follow the command](#sqs-options-must-follow-the-command).

**Action Required:** Replace uses of the removed `tree` command. Check scripts that parse the help output, pass a leading `-D`, rely on an option taking the value that follows `--`, or pass `sqs` a queue name that starts with `-` after `--`.

### shoryuken_class runs only registered workers

**Breaking:** A message runs the worker class named in its `shoryuken_class` attribute only when that class is a worker registered for a queue: by its own `shoryuken_options`, for its `queue` or the `queue` of `Shoryuken.default_worker_options`, or by `Shoryuken.register_worker` ([#1232](https://github.com/ruby-shoryuken/shoryuken/pull/1232)). `Shoryuken::ActiveJob::JobWrapper` runs only on a queue it is registered for or on a queue with no registered worker. Otherwise the message runs the worker registered for its queue, and a warning names the class. A class that is not a worker is never instantiated. `JobWrapper` is registered, when it loads, for the `queue` of `Shoryuken.default_worker_options` (`default` unless you change it before then), and for a job's queue when the process sends that job. A process that runs jobs from another queue that also has a registered worker, without sending jobs to that queue, passes the jobs' messages to that worker: the jobs do not run. On 7.0.0 to 7.0.4 Shoryuken instantiated any class that the attribute named.

**Action Required:** A worker that is not registered for any queue must be registered for the queue it should process. This includes a subclass that inherits its queue and does not call `shoryuken_options` itself: call `shoryuken_options` in it or register it with `Shoryuken.register_worker`. If a process runs ActiveJob jobs from a queue that has a registered worker of its own and never sends jobs to that queue, register `JobWrapper` for it: `Shoryuken.register_worker(queue, Shoryuken::ActiveJob::JobWrapper)`. Register it before the queue's own worker: the last class registered for a queue runs messages without the `shoryuken_class` attribute (for example from SNS), and `register_worker` makes its class the last one. See [[How the default registry picks the worker|Worker registry#how-the-default-registry-picks-the-worker]].

### The [FAIL] lines go to stderr

**Breaking:** `shoryuken check`, `shoryuken sqs` and the daemonize check of `shoryuken start` (`-d` without `-L`) print their `[FAIL]` lines to stderr, not stdout ([#1225](https://github.com/ruby-shoryuken/shoryuken/pull/1225)). The exit status stays 1. The `[FAIL]` lines are red when stderr is a terminal, whether or not stdout is one. On 7.0.0 to 7.0.4 the `[FAIL]` lines of `shoryuken sqs` and of the `shoryuken start` daemonize check went to stdout.

**Action Required:** A script that reads the failure from stdout must read stderr. See [[Check the configuration|Shoryuken options#check-the-configuration]].

### aws config section reaches more processes

**Breaking:** The `aws` section of `config/shoryuken.yml` now reaches a process that enqueues without running `shoryuken` (a raw worker's `perform_async`/`perform_in`/`perform_at`, the ActiveJob adapters) and `shoryuken sqs`, not only the `shoryuken -C` process ([#1196](https://github.com/ruby-shoryuken/shoryuken/pull/1196)). Such a process that loads no configuration file with `-C` and leaves `Shoryuken.options[:aws]` empty now takes the region, endpoint and credentials set in that file over its AWS SDK settings (`AWS_REGION`, `AWS_ENDPOINT_URL_SQS`, `~/.aws/config`), so it can send to another region or endpoint than on 7.0.0 to 7.0.4. The file is `config/shoryuken.yml` under the Rails root, else under the current directory. When it cannot be read (its ERB needs Rails and the process does not load Rails, invalid YAML, an `aws` value that is not a mapping), Shoryuken logs a warning and uses the AWS SDK settings, as before. A process that raised `Aws::Errors::MissingRegionError` now uses the file.

**Action Required:** To keep the AWS SDK settings, remove those keys from the file or set `Shoryuken.sqs_client` in a process that runs your app code. `shoryuken sqs` does not use `Shoryuken.sqs_client`; it accepts `-C`/`--config <path>` to read the section from another file, and `-e` overrides its `endpoint`. A `-C` file that cannot be read prints one `[FAIL]` line and exits with status 1. See [[aws|Shoryuken options#aws]].

### perform signature check

**Breaking:** `shoryuken check` fails, and `shoryuken start` logs a warning, for a worker of a configured queue whose `perform` cannot be called as `perform(sqs_msg, body)` (batch: `perform(sqs_msgs, bodies)`) ([#1200](https://github.com/ruby-shoryuken/shoryuken/pull/1200)). `check` prints, for example, `[FAIL] SigWorker#perform must accept (sqs_msg, body); it takes (name)` for a wrong signature and `[FAIL] TypoWorker must define perform(sqs_msg, body)` for a missing or non-public `perform`, and exits with status 1. On 7.0.0 to 7.0.4 `shoryuken start` booted such a worker without a warning, and it failed on every message, which came back after each visibility timeout. A worker that defines `perform` only through `method_missing` also fails `check`; `start` still boots it. `DefaultWorkerRegistry#workers` returns every worker class registered for the queue, the last registered one last; 7.0.0 to 7.0.4 returned only the last one.

**Action Required:** Fix the `perform` that the `[FAIL]` line names. See [[Check the configuration|Shoryuken options#check-the-configuration]].

### ActiveJob delays round up

**Breaking:** ActiveJob `set(wait:)` and `set(wait_until:)` round a delay up to whole seconds, as a raw worker `perform_in`/`perform_at` does, so a job never runs earlier than asked ([#1210](https://github.com/ruby-shoryuken/shoryuken/pull/1210)). On 7.0.0 to 7.0.4 they round to the nearest second: a FIFO delay under 0.5 seconds is sent with no delay, and a delay over 900 and under 900.5 seconds is sent with 900 seconds. A FIFO delay of 0.5 seconds or more and a delay of 900.5 seconds or more already raised an error on 7.0.0 to 7.0.4. A delay of a fraction of a second on a FIFO queue now raises `Shoryuken::Errors::FifoDelayNotSupportedError`, and a delay over 900 seconds raises `Shoryuken::Errors::InvalidDelayError`.

**Action Required:** A delay that 7.0.0 to 7.0.4 rounded down now raises: a delay of a fraction of a second on a FIFO queue, and a delay over 900 and under 900.5 seconds. Do not delay jobs on a FIFO queue (with `retry_on`, set `wait: 0`), and keep delays at 900 seconds or less. See [[Rails Integration Active Job]].

### Raw perform_in and perform_at delays

**Breaking:** A raw worker `perform_at`/`perform_in` sends a time in the past or a negative interval with a delay of 0, and raises `Shoryuken::Errors::FifoDelayNotSupportedError` for a delay on a FIFO queue, as the ActiveJob adapter does ([#1163](https://github.com/ruby-shoryuken/shoryuken/pull/1163)). On 7.0.0 to 7.0.4 both cases raised `Aws::SQS::Errors::InvalidParameterValue` from SQS, except that a time or interval less than 1 second in the past sent a delay of 0. The FIFO check runs before the send. An interval of 0 on a FIFO queue is still sent.

**Action Required:** Code that rescues `Aws::SQS::Errors::InvalidParameterValue` for the FIFO case must rescue `Shoryuken::Errors::FifoDelayNotSupportedError` (or `Shoryuken::Errors::BaseError`) instead. See [[Sending a message]].

### sqs options must follow the command

**Breaking:** `shoryuken sqs` exits with status 1 when `-e`/`--endpoint` comes before the command ([#1124](https://github.com/ruby-shoryuken/shoryuken/pull/1124)). On 7.0.0 to 7.0.4 `sqs -e URL ls` printed the help of `ls` and exited with status 0 without running it; now it fails with `Options must follow the command` and shows the command with the options after it (`sqs ls -e URL`). `sqs -e URL` with no command still prints the command list and exits with status 0.

**Action Required:** Put the options after the command: `sqs ls -e URL`. See [[Shoryuken SQS CLI]].

### Fatal dispatch error exits 1

**Breaking:** `shoryuken start` exits with status 1 when a fatal dispatch error stops it: SQS still fails after the fetch retries ([#1122](https://github.com/ruby-shoryuken/shoryuken/pull/1122)). On 7.0.0 to 7.0.4 the process soft-shut down and exited with status 0, so a supervisor (systemd `Restart=on-failure`, Kubernetes, ...) took the crash for a clean stop and did not restart it. A USR1 sent by an operator and a TERM or INT shutdown still exit with status 0.

**Action Required:** None. See [[Signals]].

### Unsupported body_parser raises

**Breaking:** An unsupported worker `body_parser` raises `Shoryuken::Errors::InvalidConfigurationError` when the worker class loads ([#1120](https://github.com/ruby-shoryuken/shoryuken/pull/1120)). A value other than `:json`, `:text`, `nil`, a Proc or an object responding to `parse` or `load` (for example `:JSON`, `'json'`, `JSON.method(:parse)`) was accepted on 7.0.0 to 7.0.4 and every message got a `nil` body; with `auto_delete` the message was then deleted. A value from `default_worker_options` is checked too.

**Action Required:** Replace the value that the error names with a supported one. See [[body_parser|Worker options#body_parser]].

### Unknown command, option or argument exits 1

**Breaking:** `shoryuken` exits with status 1 on an unknown command, an unknown option, an extra argument, a missing argument, a non-numeric option value, an ambiguous command prefix, and a missing value of a numeric option, `-q`/`--queues` or `-a`/`--attributes` ([#1102](https://github.com/ruby-shoryuken/shoryuken/pull/1102)). On 7.0.0 to 7.0.4 Thor printed the error and exited with status 0, for `start`, `version` and the `sqs` subcommands, so scripts and process managers took a command that did nothing for a success. An unknown option now fails with `Unknown switches`: `start --bogus` printed `ERROR: "shoryuken start" was called with arguments ["--bogus"]` on 7.0.0 to 7.0.4, and `sqs ls --bogus` took the option as the queue name prefix.

**Action Required:** Fix commands and scripts that relied on the exit status 0 for the errors above.

### ActiveJob delays over 15 minutes raise InvalidDelayError

**Breaking:** ActiveJob `set(wait:)`/`set(wait_until:)` over 15 minutes raises `Shoryuken::Errors::InvalidDelayError` ([#1091](https://github.com/ruby-shoryuken/shoryuken/pull/1091)). On 7.0.0 to 7.0.4 it raised a bare `RuntimeError` with the same message.

**Action Required:** A `rescue RuntimeError` written for 7.0.0 to 7.0.4 no longer catches it; rescue `Shoryuken::Errors::InvalidDelayError` or `Shoryuken::Errors::BaseError`. See [[Rails Integration Active Job]].

### Unknown worker option keys raise

**Breaking:** `shoryuken_options` rejects unknown worker option keys when the worker class loads ([#1071](https://github.com/ruby-shoryuken/shoryuken/pull/1071)). A mistyped key (for example `auto_delte`) now raises `Shoryuken::Errors::InvalidConfigurationError` naming the worker and the key, instead of being silently ignored. Workers with any other key, including the formerly documented but unused `sqs`, no longer load. Known keys: `queue`, `delete`, `auto_delete`, `auto_visibility_timeout`, `retry_intervals`, `batch`, `body_parser` and `non_retryable_exceptions`.

**Action Required:** Remove or fix the key that the error names (`<WorkerClass>.<key>`). See [[Option validation|Worker options#option-validation]].

## Other changes

The changes below ship in 8.0. The [CHANGELOG](https://github.com/ruby-shoryuken/shoryuken/blob/main/CHANGELOG.md) lists them as fixes or enhancements, not breaking changes.

### QueueNotFoundError for QueueDoesNotExist

`Shoryuken::Client.queues`, a raw worker `perform_async`, `perform_in` and `perform_at`, and ActiveJob `perform_later` and `perform_all_later` raise `Shoryuken::Errors::QueueNotFoundError` for a missing queue that SQS reports as `Aws::SQS::Errors::QueueDoesNotExist`, as they do for `Aws::SQS::Errors::NonExistentQueue` ([#1183](https://github.com/ruby-shoryuken/shoryuken/pull/1183)). On 7.0.0 to 7.0.4 they raised the raw `Aws::SQS::Errors::QueueDoesNotExist` (the error of the current SQS JSON protocol and of ElasticMQ) for a queue given by name, URL or ARN. The error comes when the process first uses the queue; a queue deleted after that still gives an AWS SDK error.

**Action Required:** A `rescue Aws::SQS::Errors::QueueDoesNotExist` written for 7.0.0 to 7.0.4 no longer catches it: rescue `Shoryuken::Errors::QueueNotFoundError` (or `Shoryuken::Errors::BaseError`) instead. See [[New Error Class Hierarchy|Upgrading to 7.0#new-error-class-hierarchy]].

### Global option validation

`shoryuken start` validates its options before it loads queues and workers ([#1067](https://github.com/ruby-shoryuken/shoryuken/pull/1067)). A configuration that started before can now fail to start with `Shoryuken::Errors::InvalidConfigurationError`, for example `concurrency: 0` or a malformed `queues` entry. An unknown key only logs a warning: check it for a typo. A key that names a Ruby-only setting gets a warning naming its Ruby setter instead ([#1321](https://github.com/ruby-shoryuken/shoryuken/pull/1321), see [[Options set in Ruby|Shoryuken options#options-set-in-ruby]]).

**Action Required:** Fix the option that the error names by its key path (`groups.<name>.<key>` inside a group). See [[Option validation|Shoryuken options#option-validation]].

### launcher_executor accepts any executor

`Shoryuken.launcher_executor` accepts any object that responds to `post`, `running?`, `shutdown`, `wait_for_termination` and `kill` ([#1123](https://github.com/ruby-shoryuken/shoryuken/pull/1123)). In 7.0.0 to 7.0.4 it must be a concurrent-ruby executor: with any other executor, no message is processed, and each one fails with `executor not recognized`.

**Action Required:** None if you use the default executor. A custom executor must respond to the five methods above; its `post` must run the block on another thread and return without waiting for it. See [[launcher_executor|Shoryuken options#launcher_executor]].

### send_message and send_messages do not change the caller's Hash

`Shoryuken::Queue#send_message` with a Hash, and `#send_messages(entries: [...])`, no longer change the Hash or the batch entries you pass ([#1271](https://github.com/ruby-shoryuken/shoryuken/pull/1271)). On 7.0.0 to 7.0.4 they wrote into the Hash or entries you passed: the JSON-encoded body (for a Hash `message_body`) and, on a FIFO queue, the default `message_group_id` and the generated `message_deduplication_id` (7.0.4 generated none with `Shoryuken.fifo_message_deduplication = false`). A Hash reused with a new body on a FIFO queue kept the first message's deduplication ID, and SQS dropped the next message without an error within the 5-minute deduplication window; with that setting at `false`, no ID was written and the reused Hash sent none. A frozen Hash raised `FrozenError` when Shoryuken had to write to it (a Hash `message_body`, or a FIFO queue missing a `message_group_id` or a generated `message_deduplication_id`); now such a send succeeds. `send_messages` with an Array was not affected. Client middleware that changes a nested Hash in place (for example `message_attributes`) still changes the Hash you passed to `#send_message`. For `#send_messages` this is new in 8.0: on 7.0.0 to 7.0.4 batch sends skipped the client middleware.

**Action Required:** Only for code that reads the generated values or the JSON-encoded body back from its own Hash after the send. `Shoryuken::Queue#send_message_parameters(options)` (new) returns the parameters `#send_message` sends, without `queue_url` and before client middleware runs. With the `:shoryuken` adapter, `job.sqs_send_message_parameters` still holds those parameters after `perform_later`; the `:shoryuken_concurrent_send` adapter sets them when its background send runs. See [[Sending a message]].

### Daemon mode checks

Daemon mode checks the merged options of the configuration file and the CLI ([#1199](https://github.com/ruby-shoryuken/shoryuken/pull/1199)). `shoryuken start -d` now starts when the log file comes from `logfile` in the configuration file; 7.0.0 to 7.0.4 fail with `You should set a logfile if you're going to daemonize`. `daemon: true` in the configuration file without a log file makes `shoryuken check` fail and `shoryuken start` exit with status 1; 7.0.0 to 7.0.4 exit with status 0, and the daemon crashes. In daemon mode (`-d` or `daemon: true`), `shoryuken start` fails before it forks on an invalid option value: it prints `[FAIL]` to stderr and exits with status 1. Without `-r` or `require`, it also fails there on a queue that does not exist or a `polling_strategy` that resolves to no class; 7.0.0 to 7.0.4 load the queues and workers after the fork, so the command exits with status 0 and a queue that does not exist is reported only in the log file. The process deletes its pidfile when it exits, if the file still holds its process ID.

**Action Required:** With `daemon: true` in the configuration file, set a log file (`logfile` in the file or `-L` on the CLI): without one, `shoryuken check` fails and `shoryuken start` exits with status 1. See [[Daemon mode|Shoryuken options#daemon-mode]].

### Logger setters and the logfile option

`Shoryuken.logger=` and `Shoryuken::Logging.logger=` set the same logger, and both apply in any order: the last one set wins, and `Shoryuken.logger` and `Shoryuken::Logging.logger` always return the same logger ([#1268](https://github.com/ruby-shoryuken/shoryuken/pull/1268)). `Shoryuken.logger = nil` now sets a null logger that writes to `/dev/null`; on 7.0.0 to 7.0.4 it stored `nil` and the reader fell back to `Shoryuken::Logging.logger`, so logging continued. `shoryuken -L <logfile>` (or `logfile` in the configuration file) now always points the log at the file: it replaces any logger set or read before it, for example in a Rails initializer, as in 6.2.1. On 7.0.0 to 7.0.4 `-L` kept a logger that had been read or set before the logfile was opened, so it was ignored or lost to a logger set in a Rails initializer. A logger set in a `-r` file loads after `-L` and replaces it; 7.0.0 to 7.0.4 ignored `Shoryuken::Logging.logger=` in a `-r` file when `-v` was given, and the server kept logging to stdout.

**Action Required:** If you set a logger in a Rails initializer and start the server with `-L` or `logfile`, the log file now replaces your logger: set it in a `-r` file instead, or drop `-L`. Code that sets `Shoryuken.logger = nil` now loses its logs: the null logger writes to `/dev/null`. See [[Logging]].

### Client middleware for batch sends

`Shoryuken::Queue#send_messages` runs the client middleware for each message of the batch, so ActiveJob `perform_all_later` runs it too ([#1233](https://github.com/ruby-shoryuken/shoryuken/pull/1233)). In 7.0.0 to 7.0.4 batch sends skipped the client middleware: a middleware that adds message attributes (such as a tracing context) did not run for them.

**Action Required:** None if you have no client middleware. An existing middleware now runs for batch sends too: its `call` gets the batch entry with `queue_url`, and code after `yield` runs before the batch is sent. See [[Client middleware|Middleware#client-middleware]].
