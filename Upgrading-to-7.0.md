# Upgrading to Shoryuken 7.0

This guide covers the breaking changes and new features introduced in Shoryuken 7.0.

## Table of Contents

- [Ruby and Rails Version Requirements](#ruby-and-rails-version-requirements)
- [Breaking Changes](#breaking-changes)
    - [New Error Class Hierarchy](#new-error-class-hierarchy)
    - [Shoryuken::Shutdown Removed](#shoryukenshutdown-removed)
    - [FIFO Queue Delay Validation](#fifo-queue-delay-validation)
    - [Core Class Extensions Removed](#core-class-extensions-removed)
    - [Concurrent-Ruby Replaced](#concurrent-ruby-replaced)
    - [ActiveJob Wrapper Class Renamed](#activejob-wrapper-class-renamed)
    - [ActiveJob Require Paths Changed](#activejob-require-paths-changed)
    - [AWS Config Section Now Applied](#aws-config-section-now-applied)
- [New Features](#new-features)
    - [Bulk ActiveJob Enqueuing](#bulk-activejob-enqueuing)
    - [ActiveJob Continuations Support](#activejob-continuations-support)
    - [CurrentAttributes Persistence](#currentattributes-persistence)
    - [Logging Context in Fiber Storage](#logging-context-in-fiber-storage)
- [Changes in 7.0.x Patch Releases](#changes-in-70x-patch-releases)
- [Upgrade Steps](#upgrade-steps)

## Ruby and Rails Version Requirements

### Minimum Ruby Version: 3.2.0

**Breaking:** Shoryuken 7.0 requires Ruby 3.2.0 or higher. Ruby 3.1 reached end-of-life in March 2025 and is no longer supported.

**Supported Ruby versions:**

- Ruby 3.2
- Ruby 3.3
- Ruby 3.4
- Ruby 4.0

**Action Required:** If you're using Ruby 3.1 or older, you must upgrade to Ruby 3.2+ or remain on Shoryuken 6.x.

**Note:** Shoryuken 7.0.x supports Ruby 3.2. Releases after 7.0.x require Ruby 3.3.0 or higher. On Ruby 3.2, upgrade Ruby or stay on Shoryuken 7.0.x.

### Minimum Rails Version: 7.2

**Breaking:** Shoryuken 7.0 requires Rails 7.2 or higher. Rails 7.0 (April 2025) and 7.1 (October 2025) reached end-of-life.

**Supported Rails versions:**

- Rails 7.2
- Rails 8.0
- Rails 8.1

**Action Required:** If you're using Rails 7.1 or older, you must upgrade to Rails 7.2+ or remain on Shoryuken 6.x.

**Note:** Shoryuken 7.0.x supports Rails 7.2. Releases after 7.0.x support Rails 8.0 and 8.1. On Rails 7.2, upgrade Rails or stay on Shoryuken 7.0.x.

## Breaking Changes

### New Error Class Hierarchy

**Breaking:** Generic Ruby exceptions (`ArgumentError`, `RuntimeError`) have been replaced with domain-specific error classes under the `Shoryuken::Errors` module. For a queue that does not exist, `Shoryuken::Errors::QueueNotFoundError` replaces the AWS SDK errors `Aws::SQS::Errors::NonExistentQueue` and `Aws::Errors::NoSuchEndpointError`, which 6.x re-raised. Since [#1183](https://github.com/ruby-shoryuken/shoryuken/pull/1183) it also replaces `Aws::SQS::Errors::QueueDoesNotExist` (see [Changes in 7.0.x Patch Releases](#changes-in-70x-patch-releases)).

#### New Error Classes

All Shoryuken errors now inherit from `Shoryuken::Errors::BaseError`:

- `Shoryuken::Errors::QueueNotFoundError` - Raised when a queue doesn't exist or is inaccessible
- `Shoryuken::Errors::InvalidConfigurationError` - Raised for configuration validation failures
- `Shoryuken::Errors::InvalidWorkerRegistrationError` - Raised for worker registration conflicts
- `Shoryuken::Errors::InvalidPollingStrategyError` - Raised for invalid polling strategy configuration
- `Shoryuken::Errors::InvalidEventError` - Raised for invalid lifecycle event names
- `Shoryuken::Errors::InvalidDelayError` - Raised by `perform_in` and `perform_at` when a delay exceeds the SQS 15-minute maximum. In 7.0.0 to 7.0.4 the ActiveJob adapter raises a `RuntimeError` for this; since [#1091](https://github.com/ruby-shoryuken/shoryuken/pull/1091) it raises `Shoryuken::Errors::InvalidDelayError` (see [Changes in 7.0.x Patch Releases](#changes-in-70x-patch-releases))
- `Shoryuken::Errors::FifoDelayNotSupportedError` - Raised when a delay is used with a FIFO queue: by the ActiveJob adapter since 7.0.1, by `perform_in` and `perform_at` since [#1163](https://github.com/ruby-shoryuken/shoryuken/pull/1163) (see [Changes in 7.0.x Patch Releases](#changes-in-70x-patch-releases))
- `Shoryuken::Errors::InvalidArnError` - Raised for invalid ARN format

#### Migration Guide

**Before (Shoryuken 6.x):**

```ruby
begin
  Shoryuken::Client.queues(queue_name)
rescue Aws::SQS::Errors::NonExistentQueue => e
  # Handle error
end
```

**After (Shoryuken 7.0):**

```ruby
begin
  Shoryuken::Client.queues(queue_name)
rescue Shoryuken::Errors::QueueNotFoundError => e
  # Handle error
end
```

`QueueNotFoundError` is not an AWS SDK error, so a 6.x `rescue Aws::SQS::Errors::NonExistentQueue` or `rescue Aws::Errors::NoSuchEndpointError` no longer catches it. Since [#1183](https://github.com/ruby-shoryuken/shoryuken/pull/1183), a `rescue Aws::SQS::Errors::QueueDoesNotExist` no longer catches it either (see [Changes in 7.0.x Patch Releases](#changes-in-70x-patch-releases)).

**Action Required:** Update your error handling to catch the new specific error classes. If you want to catch all Shoryuken errors, you can rescue `Shoryuken::Errors::BaseError`.

```ruby
begin
  # Shoryuken operations
rescue Shoryuken::Errors::BaseError => e
  # Handle all Shoryuken-specific errors
end
```

### Shoryuken::Shutdown Removed

**Breaking:** The `Shoryuken::Shutdown` class has been removed.

This class was unused since the Celluloid removal in 2016. It was originally used to raise on worker threads during hard shutdown but is no longer needed. The current shutdown flow uses `Interrupt` and executor-level shutdown instead.

**Action Required:** If your code references `Shoryuken::Shutdown`, remove those references. The shutdown behavior is now handled internally through the `Interrupt` exception and the launcher's shutdown lifecycle.

### FIFO Queue Delay Validation

**Breaking:** Using `delay` with FIFO queues now raises an error. In 7.0.0 it is an `ArgumentError`. Since 7.0.1 it is `Shoryuken::Errors::FifoDelayNotSupportedError` ([#957](https://github.com/ruby-shoryuken/shoryuken/pull/957)). This check is in the ActiveJob adapter; `perform_in` and `perform_at` have it since [#1163](https://github.com/ruby-shoryuken/shoryuken/pull/1163).

FIFO queues do not support per-message `DelaySeconds`. Previously, this would cause confusing AWS errors, especially with ActiveJob's `retry_on` (Rails 6.1+ defaults to `wait: 3.seconds`).

**Before (Shoryuken 6.x):**

```ruby
# Would silently fail or produce confusing AWS errors
MyJob.set(wait: 3.seconds).perform_later
```

**After (Shoryuken 7.0):**

```ruby
# Raises a clear error with guidance
MyJob.set(wait: 3.seconds).perform_later
# 7.0.0:
# => ArgumentError: FIFO queue 'my_queue.fifo' does not support
#    per-message delays. When using ActiveJob retry_on with FIFO queues, set `wait: 0`.
# Since 7.0.1:
# => Shoryuken::Errors::FifoDelayNotSupportedError: FIFO queue 'my_queue.fifo' does not support
#    per-message delays. When using ActiveJob retry_on with FIFO queues, set `wait: 0`.
```

**Action Required:**

1. If using FIFO queues with ActiveJob's `retry_on`, set `wait: 0`:

   ```ruby
   retry_on SomeException, wait: 0, attempts: 3
   ```

2. If you need delayed retries with FIFO queues, implement a custom retry strategy using SQS dead-letter queues or application-level retry logic. A dead-letter queue breaks the order of a message group, see [[FIFO Queues|FIFO Queues#failures-and-dead-letter-queues]].

**Fixes:** [#924](https://github.com/ruby-shoryuken/shoryuken/issues/924)

### Core Class Extensions Removed

**Breaking:** All monkey-patching of core Ruby classes (`Hash` and `String`) has been removed.

Shoryuken no longer extends core classes. Instead, it provides utility modules:

- `Shoryuken::Helpers::HashUtils.deep_symbolize_keys` - Replaces `Hash#deep_symbolize_keys`
- `Shoryuken::Helpers::StringUtils.constantize` - Replaces `String#constantize`

**Action Required:** This should not affect most users, as these were internal APIs. If you were relying on Shoryuken adding these methods to core classes, you'll need to:

1. Use ActiveSupport directly if you need these methods globally
2. Use Shoryuken's utility methods directly:

   ```ruby
   Shoryuken::Helpers::HashUtils.deep_symbolize_keys(my_hash)
   Shoryuken::Helpers::StringUtils.constantize('MyClass')
   ```

### Concurrent-Ruby Replaced

**Breaking:** Internal concurrent data structures from `concurrent-ruby` have been replaced with pure Ruby implementations.

This is mostly an internal change, but if you were directly accessing these internal structures, they've been replaced:

- `Concurrent::AtomicFixnum` → `Shoryuken::Helpers::AtomicCounter`
- `Concurrent::AtomicBoolean` → `Shoryuken::Helpers::AtomicBoolean`
- `Concurrent::Hash` → `Shoryuken::Helpers::AtomicHash`

**Note:** The `concurrent-ruby` gem is still a dependency and used for other purposes (like the thread pool executor).

**Action Required:** If you were accessing Shoryuken's internal concurrent data structures (unlikely for most users), update your references to use the new helper classes.

### ActiveJob Wrapper Class Renamed

**Breaking:** The ActiveJob wrapper class was renamed from `ActiveJob::QueueAdapters::ShoryukenAdapter::JobWrapper` to `Shoryuken::ActiveJob::JobWrapper` ([#902](https://github.com/ruby-shoryuken/shoryuken/pull/902)).

Each ActiveJob message carries this class name in its `shoryuken_class` message attribute. The 6.x class does not exist in 7.0, and the 7.0 class does not exist in 6.x. So a worker of one version cannot use the name in a message enqueued by the other version, and falls back to the worker registered for the queue (see [[Worker registry]]):

- When no worker is registered for the queue, the worker logs `No worker found for <queue>` and does not delete the message, so the job does not run. See [[What happens to the message|ERROR No worker found for queue#what-happens-to-the-message]].
- When a worker is registered for the queue, that worker gets the message.

**Action Required:** Drain the ActiveJob queues before you deploy 7.0 or roll back to 6.x, even when some old jobs still run, and do not run both versions side by side. See [Drain the ActiveJob Queues Before You Deploy](#10-drain-the-activejob-queues-before-you-deploy).

### ActiveJob Require Paths Changed

**Breaking:** The ActiveJob adapter files moved to Rails-compliant paths ([#902](https://github.com/ruby-shoryuken/shoryuken/pull/902)). A `require` of an old path raises `LoadError` on 7.0.

| 6.x path | 7.0 path |
| --- | --- |
| `shoryuken/extensions/active_job_adapter` | `active_job/queue_adapters/shoryuken_adapter` |
| `shoryuken/extensions/active_job_concurrent_send_adapter` | `active_job/queue_adapters/shoryuken_concurrent_send_adapter` |
| `shoryuken/extensions/active_job_extensions` | `active_job/extensions` |

**Action Required:** If your code requires one of the old paths, replace it with the new path.

### AWS Config Section Now Applied

**Breaking:** Since 7.0.0 ([#915](https://github.com/ruby-shoryuken/shoryuken/pull/915)), `shoryuken start` with `-C` passes the `aws` section of that file to `Aws::SQS::Client.new` when `Shoryuken.sqs_client` is not set. 6.x read the section but did not use it.

A key that is not an `Aws::SQS::Client` option stops the process at boot with `ArgumentError` (``invalid configuration option `:receive_message'``). A valid `region`, `endpoint`, or credentials key wins over the AWS SDK settings (`AWS_REGION`, `AWS_ENDPOINT_URL_SQS`, `~/.aws/config`), so the worker can poll another region or endpoint than on 6.x.

Old config files can still hold 2.x-era keys (`receive_message`, `account_id`, `sns_endpoint`, `sqs_endpoint`), because 3.x through 6.x ignored the section.

**Action Required:** Before you upgrade, remove the `aws` section from the file you pass with `-C`, or keep only valid `Aws::SQS::Client` options. Check that `region` and `endpoint` there match your AWS SDK settings. See [[aws|Shoryuken options#aws]] for how the section works now.

## New Features

### Bulk ActiveJob Enqueuing

**New in Rails 7.1+:** Shoryuken now supports efficient bulk job enqueuing through `ActiveJob.perform_all_later`.

The `enqueue_all` method uses SQS's `send_message_batch` API to enqueue multiple jobs efficiently:

- Automatically batches jobs in groups of 10 (SQS limit); since [#1164](https://github.com/ruby-shoryuken/shoryuken/pull/1164), a batch also holds up to 1 MiB in total
- Groups jobs by queue name for efficient multi-queue handling

**Usage:**

```ruby
# Enqueue multiple jobs at once
ActiveJob.perform_all_later(
  MyJob.new(arg1),
  MyJob.new(arg2),
  AnotherJob.new(arg3)
)
```

This is significantly more efficient than enqueueing jobs individually.

See [[Bulk Enqueuing]] for details, including how it handles delayed jobs.

### ActiveJob Continuations Support

**New in Rails 8.1+:** Shoryuken now supports ActiveJob Continuations, allowing jobs to checkpoint their progress and resume after interruption.

When Shoryuken receives a shutdown signal, the `stopping?` method in the ActiveJob adapter signals to jobs that they should checkpoint and reschedule themselves.

**How it works:**

1. Shoryuken tracks shutdown state in the Launcher via the `stopping?` flag
2. Jobs can check if a shutdown is in progress and checkpoint their work
3. Jobs can reschedule themselves to resume after the interruption
4. Sends a resume time in the past with delay 0, so the job is delivered at once (since [#1091](https://github.com/ruby-shoryuken/shoryuken/pull/1091); 7.0.0 to 7.0.4 send the negative delay, which SQS rejects with `Aws::SQS::Errors::InvalidParameterValue`)

**Usage:** Refer to Rails PR [#55127](https://github.com/rails/rails/pull/55127) for details on implementing job continuations.

See [[ActiveJob Continuations]].

### CurrentAttributes Persistence

**New:** Rails `ActiveSupport::CurrentAttributes` can now flow from enqueue to job execution.

See [[CurrentAttributes]] for details.

This feature automatically serializes current attributes into the job payload when enqueuing and restores them before execution.

**Setup:**

```ruby
# In an initializer (e.g., config/initializers/shoryuken.rb)
require 'shoryuken/active_job/current_attributes'

# Specify which CurrentAttributes classes to persist
Shoryuken::ActiveJob::CurrentAttributes.persist('MyApp::Current')
Shoryuken::ActiveJob::CurrentAttributes.persist('AnotherApp::Current')
```

**Example:**

```ruby
class Current < ActiveSupport::CurrentAttributes
  attribute :user_id, :request_id
end

# When enqueueing
Current.user_id = 123
Current.request_id = 'abc-def'
MyJob.perform_later(args)

# When job executes, these will be restored:
# Current.user_id => 123
# Current.request_id => 'abc-def'
```

**Note:** This feature is based on Sidekiq's approach and uses `ActiveJob::Arguments` for serialization.

### Logging Context in Fiber Storage

**Enhancement:** Logging context now uses fiber storage (`Fiber[]`) instead of `Thread.current[]`.

`Thread.current[]` was already local to one fiber, so this does not change the isolation between fibers. The change: a fiber or thread that a worker creates while it processes a message now starts with a copy of that message's logging context, so its log lines carry that context. Before, it started with no context.

**Action Required:** None.

### Other Enhancements

- **Zeitwerk Autoloading:** Replaces manual require statements with Zeitwerk-based autoloading, reducing startup overhead
- **SendMessageBatch Limit:** Increased to 1MB to align with AWS limits ([#864](https://github.com/ruby-shoryuken/shoryuken/pull/864))
- **Server-Side Logging:** Configurable server-side logging ([#844](https://github.com/ruby-shoryuken/shoryuken/pull/844))
- **Thread Priority:** Uses `-1` as thread priority ([#825](https://github.com/ruby-shoryuken/shoryuken/pull/825))
- **InlineExecutor:** Added support for `message_attributes` ([#835](https://github.com/ruby-shoryuken/shoryuken/pull/835))
- **Rails 7.2 Compatibility:** Added `enqueue_after_transaction_commit?` ([#777](https://github.com/ruby-shoryuken/shoryuken/pull/777))
- **YARD Documentation:** Comprehensive YARD documentation with 100% coverage
- **Trusted Publishing:** Improved gem security with trusted publishing ([#840](https://github.com/ruby-shoryuken/shoryuken/pull/840))

## Changes in 7.0.x Patch Releases

The 7.0.x patch releases are bug-fix releases. They also add the opt-in settings and options below, whose defaults keep the 7.0.0 behavior. One change is not opt-in: since 7.0.1 the FIFO delay error is `Shoryuken::Errors::FifoDelayNotSupportedError` instead of `ArgumentError`, so a `rescue ArgumentError` written for 7.0.0 no longer catches it. Rescue `Shoryuken::Errors::FifoDelayNotSupportedError` (or `Shoryuken::Errors::BaseError`) instead. The option validation, the ActiveJob delay error and delay rounding, the `perform_in` and `perform_at` delay changes, the `QueueNotFoundError` for `QueueDoesNotExist`, the `body_parser` check, the `perform` signature check, the exit status after a fatal dispatch error, the `aws` section read without `-C`, the `[FAIL]` lines on stderr, the daemon mode checks, the CLI rebuild on `OptionParser`, the `sqs` endpoint option position, the unknown-command exit status, the Ruby 3.2 drop, the Rails 7.2 removal, the `default_worker_options` String key check, the `shoryuken_class` worker check, the logger setter order, the `-L` last-writer behavior and the `Shoryuken.logger = nil` null logger below are not opt-in either.

- **7.0.1:** The `non_retryable_exceptions` worker option deletes a message at once when the worker raises one of the listed exceptions, instead of retrying it ([#958](https://github.com/ruby-shoryuken/shoryuken/pull/958)). See [[Worker options]].
- **7.0.1:** The FIFO delay error is now `Shoryuken::Errors::FifoDelayNotSupportedError` (see [FIFO Queue Delay Validation](#fifo-queue-delay-validation)).
- **7.0.2:** A custom polling strategy can be set per processing group with `Shoryuken.add_group(group, concurrency, polling_strategy: MyStrategy)`. See [[Polling strategies]].
- **7.0.3:** `Shoryuken.active_job_fifo_message_deduplication = false` stops the ActiveJob adapter from generating its own `message_deduplication_id` (a hash of the body without `job_id` and `enqueued_at`) for FIFO queues. Default: `true`.
- **7.0.4:** `Shoryuken.fifo_message_deduplication = false` stops `perform_async`, `Queue#send_message` and `Queue#send_messages` from generating a `message_deduplication_id` (a SHA-256 of the body) for FIFO queues. Default: `true`.
- **[#1091](https://github.com/ruby-shoryuken/shoryuken/pull/1091):** ActiveJob `set(wait:)` or `set(wait_until:)` with a delay over 15 minutes raises `Shoryuken::Errors::InvalidDelayError`. 7.0.0 to 7.0.4 raise a `RuntimeError` with the same message; a `rescue RuntimeError` written for them no longer catches it. Rescue `Shoryuken::Errors::InvalidDelayError` (or `Shoryuken::Errors::BaseError`) instead. See [[Rails Integration Active Job]].
- **[#1163](https://github.com/ruby-shoryuken/shoryuken/pull/1163):** `perform_in` and `perform_at` send the message at once (delay 0) for a time in the past or a negative interval, and a delay on a FIFO queue raises `Shoryuken::Errors::FifoDelayNotSupportedError` before the send. 7.0.0 to 7.0.4 raise `Aws::SQS::Errors::InvalidParameterValue` from SQS in both cases. A `rescue Aws::SQS::Errors::InvalidParameterValue` written for the FIFO case no longer catches it: rescue `Shoryuken::Errors::FifoDelayNotSupportedError` (or `Shoryuken::Errors::BaseError`) instead. See [[Sending a message]].
- **[#1183](https://github.com/ruby-shoryuken/shoryuken/pull/1183):** `Shoryuken::Client.queues`, a raw worker `perform_async`, `perform_in` and `perform_at`, and ActiveJob `perform_later` and `perform_all_later` raise `Shoryuken::Errors::QueueNotFoundError` for a missing queue that SQS reports as `Aws::SQS::Errors::QueueDoesNotExist`, as they do for `Aws::SQS::Errors::NonExistentQueue`. 7.0.0 to 7.0.4 raise the raw `Aws::SQS::Errors::QueueDoesNotExist` (the error of the current SQS JSON protocol and of ElasticMQ) for a queue given by name, URL or ARN. A `rescue Aws::SQS::Errors::QueueDoesNotExist` written for them no longer catches it: rescue `Shoryuken::Errors::QueueNotFoundError` (or `Shoryuken::Errors::BaseError`) instead. The error comes when the process first uses the queue; a queue deleted after that still gives an AWS SDK error. See [New Error Class Hierarchy](#new-error-class-hierarchy).
- **[#1210](https://github.com/ruby-shoryuken/shoryuken/pull/1210):** ActiveJob `set(wait:)` and `set(wait_until:)` round a delay up to whole seconds, as `perform_in` and `perform_at` do, so a job never runs earlier than asked. A delay of a fraction of a second on a FIFO queue raises `Shoryuken::Errors::FifoDelayNotSupportedError`, and a delay over 900 and up to 901 seconds raises `Shoryuken::Errors::InvalidDelayError`. 7.0.0 to 7.0.4 round these delays to the nearest second: a FIFO delay under 0.5 seconds is sent with no delay, and a delay over 900 and under 900.5 seconds is sent with 900 seconds. From 0.5 and from 900.5 seconds they already raise an error. See [[Rails Integration Active Job]].
- **[#1067](https://github.com/ruby-shoryuken/shoryuken/pull/1067), [#1071](https://github.com/ruby-shoryuken/shoryuken/pull/1071):** `shoryuken start` validates its options before it loads queues and workers. A configuration that started before can now fail to start with `Shoryuken::Errors::InvalidConfigurationError`, for example `concurrency: 0` or a malformed `queues` entry. Fix the option that the error names by its key path (`groups.<name>.<key>` inside a group). An unknown key only logs a warning: check it for a typo. See [[Option validation|Shoryuken options#option-validation]]. Worker options are stricter: a worker whose `shoryuken_options` has an unknown key, for example a mistyped `auto_delte` or the formerly documented `sqs` key, now raises `Shoryuken::Errors::InvalidConfigurationError` while its class loads, so the worker does not load. Remove or fix the key that the error names (`<WorkerClass>.<key>`). See [[Option validation|Worker options#option-validation]] in [[Worker options]].
- **[#1120](https://github.com/ruby-shoryuken/shoryuken/pull/1120):** A worker `body_parser` value other than `:json`, `:text`, `nil`, a Proc or an object that responds to `parse` or `load` (for example `:JSON`, `'json'` or `JSON.method(:parse)`) raises `Shoryuken::Errors::InvalidConfigurationError` while the worker class loads, so the worker does not load. A value from `default_worker_options` is checked too. 7.0.0 to 7.0.4 accept such a value and give every message a `nil` body; with `auto_delete` the message is then deleted. See [[Worker options]].
- **[#1200](https://github.com/ruby-shoryuken/shoryuken/pull/1200):** `shoryuken check` fails, and `shoryuken start` logs a warning, for a worker of a configured queue whose `perform` cannot be called as `perform(sqs_msg, body)` (batch: `perform(sqs_msgs, bodies)`). 7.0.0 to 7.0.4 start such a worker without a warning, and it fails on every message. A worker that defines `perform` only through `method_missing` also fails `check`; `start` still boots it. Fix the `perform` that the `[FAIL]` line names. See [[Check the configuration|Shoryuken options#check-the-configuration]].
- **[#1122](https://github.com/ruby-shoryuken/shoryuken/pull/1122):** `shoryuken start` exits with status 1 when a fatal dispatch error stops it (SQS still fails after the fetch retries). 7.0.0 to 7.0.4 exit with status 0, so a process supervisor (for example systemd with `Restart=on-failure`) takes the crash for a clean stop and does not restart the process. A USR1 sent by an operator and a TERM or INT shutdown still exit with status 0. See [[Signals]].
- **[#1123](https://github.com/ruby-shoryuken/shoryuken/pull/1123):** `Shoryuken.launcher_executor` accepts any object that responds to `post`, `running?`, `shutdown`, `wait_for_termination` and `kill`. In 7.0.0 to 7.0.4 it must be a concurrent-ruby executor: with any other executor, no message is processed, and each one fails with `executor not recognized`. See [[launcher_executor|Shoryuken options#launcher_executor]].
- **[#1196](https://github.com/ruby-shoryuken/shoryuken/pull/1196):** A process that loads no configuration file with `-C` and leaves `Shoryuken.options[:aws]` empty, such as a web process that enqueues jobs or `shoryuken sqs`, builds its SQS client with the options under `aws` in `config/shoryuken.yml`. A key set there (`region`, `endpoint`, credentials) wins over the AWS SDK settings (`AWS_REGION`, `AWS_ENDPOINT_URL_SQS`, `~/.aws/config`), so such a process may send to a different region or endpoint than before the upgrade. 7.0.0 to 7.0.4 use the AWS SDK settings in such a process. To keep them, remove those keys from the file, or set `Shoryuken.sqs_client` in a process that runs your app code. `shoryuken sqs` does not use `Shoryuken.sqs_client`; it accepts `-C`/`--config <path>` to read the section from another file. See [[aws|Shoryuken options#aws]].
- **[#1225](https://github.com/ruby-shoryuken/shoryuken/pull/1225):** `shoryuken check`, `shoryuken sqs` and the daemonize check of `shoryuken start` (daemon mode without a log file) print their `[FAIL]` lines to stderr. 7.0.0 to 7.0.4 print the `[FAIL]` lines of `shoryuken sqs` and of `shoryuken start` (`-d` without `-L`) to stdout. The exit status stays 1. A script that reads the failure from stdout must read stderr. See [[Check the configuration|Shoryuken options#check-the-configuration]].
- **[#1199](https://github.com/ruby-shoryuken/shoryuken/pull/1199):** Daemon mode checks the merged options of the configuration file and the CLI. `shoryuken start -d` now starts when the log file comes from `logfile` in the configuration file; 7.0.0 to 7.0.4 fail with `You should set a logfile if you're going to daemonize`. `daemon: true` in the configuration file without a log file makes `shoryuken start` exit with status 1; 7.0.0 to 7.0.4 exit with status 0, and the daemon crashes. In daemon mode (`-d` or `daemon: true`), `shoryuken start` fails before it forks on an invalid option value: it prints `[FAIL]` to stderr and exits with status 1. Without `-r` or `require`, it also fails there on a queue that does not exist or a `polling_strategy` that resolves to no class. 7.0.0 to 7.0.4 load the queues and workers after the fork: the command exits with status 0, and a queue that does not exist is reported only in the log file. The process deletes its pidfile when it exits, if the file still holds its process ID. See [[Daemon mode|Shoryuken options#daemon-mode]].
- **[#1068](https://github.com/ruby-shoryuken/shoryuken/pull/1068):** Releases after 7.0.x require Ruby 3.3.0 or higher: Ruby 3.2 reached end-of-life (March 2026) and the supported Ruby versions become 3.3, 3.4 and 4.0. On Ruby 3.2, upgrade Ruby or stay on Shoryuken 7.0.x. See [Minimum Ruby Version](#minimum-ruby-version-320).
- **[#1102](https://github.com/ruby-shoryuken/shoryuken/pull/1102):** `shoryuken` exits with status 1 on an unknown command, an unknown option or an extra argument. 7.0.0 to 7.0.4 print the error and exit with status 0, for `start`, `version` and the `sqs` subcommands, so scripts and process managers take a command that does nothing for a success. An unknown option now fails with `Unknown switches`: 7.0.0 to 7.0.4 take `sqs ls --bogus` as the queue name prefix. An argument after `--` that starts with `-` fails with `Unknown switches` too, so `sqs purge -- -queue` no longer reaches a queue whose name starts with `-`.
- **[#1124](https://github.com/ruby-shoryuken/shoryuken/pull/1124):** `shoryuken sqs` exits with status 1 when `-e`/`--endpoint` comes before the command. 7.0.0 to 7.0.4 print the help of the command and exit with status 0 without running it: `sqs -e URL ls` now fails with `Options must follow the command` and shows the command with the options after it (`sqs ls -e URL`). `sqs -e URL` with no command still prints the command list and exits with status 0.
- **[#1160](https://github.com/ruby-shoryuken/shoryuken/pull/1160):** Releases after 7.0.x support Rails 8.0 and 8.1: Rails 7.2 reached end-of-life (August 2026). On Rails 7.2, upgrade Rails or stay on Shoryuken 7.0.x. See [Minimum Rails Version](#minimum-rails-version-72).
- **[#1166](https://github.com/ruby-shoryuken/shoryuken/pull/1166):** The `shoryuken` CLI is built on the stdlib `OptionParser`; the `thor` dependency is gone. Commands and their prefixes, option names, short aliases and clusters, defaults, value parsing, error messages (with `Did you mean?`) and exit statuses stay the same, except: help (`help`, `-h`, `--help`) lists the options with `--[no-]flag` and without Thor's brackets; `-h` and `--help` after a command print its help (`shoryuken start -h` was rejected as an unknown switch); the `tree` command that Thor added is gone; `-D N` as the first argument runs `start` with that delay (Thor took a leading `-D` for `help`); and an argument after `--` is never an option value: Thor gave it to an option left without one, so `start -q a -- b` processed the queues `a` and `b` and `start -L -- x` logged to `x`.
- **[#1250](https://github.com/ruby-shoryuken/shoryuken/pull/1250):** `shoryuken check` and `shoryuken start` fail for a key of `Shoryuken.default_worker_options` that is not a String, for example a Symbol: `check` prints `[FAIL] Shoryuken.default_worker_options takes String keys only: use 'auto_delete' instead of the Symbol key` and exits with status 1. 7.0.0 to 7.0.4 ignored such a key without a warning: workers read these options with String keys, so `Shoryuken.default_worker_options = { auto_delete: true }` and `Shoryuken.default_worker_options[:auto_delete] = true` had no effect. Both commands now exit with status 1 for a configuration that passed `check` and started before, and `Shoryuken::EnvironmentLoader.load_for_rails_console` raises `Shoryuken::Errors::InvalidConfigurationError`. `shoryuken start -d` exits with status 1 without `-r`; with `-r` the daemon logs the `[FAIL]` line to its logfile and stops while the launching command exits with status 0. Keys written after the CLI has booted, or in a process that runs neither `check` nor `start`, are not checked. Use String keys. See [[Check the configuration|Shoryuken options#check-the-configuration]] and [[Default worker options|Worker options#default-worker-options]].
- **[#1232](https://github.com/ruby-shoryuken/shoryuken/pull/1232):** Shoryuken runs the class named in the `shoryuken_class` message attribute only when that class is a worker registered for a queue, by its own `shoryuken_options` or by `Shoryuken.register_worker`. It runs `Shoryuken::ActiveJob::JobWrapper` only on a queue that it is registered for, or on a queue with no registered worker. Otherwise it runs the worker registered for the queue, and logs a warning that names the class. 7.0.0 to 7.0.4 instantiate any class that the attribute names. A worker that is not registered for any queue, such as a subclass that inherits its queue and does not call `shoryuken_options` itself, no longer gets its messages: call `shoryuken_options` in it or register it with `Shoryuken.register_worker`. See [[How the default registry picks the worker|Worker registry#how-the-default-registry-picks-the-worker]].
- **[#1268](https://github.com/ruby-shoryuken/shoryuken/pull/1268):** `Shoryuken.logger=` and `Shoryuken::Logging.logger=` set the same logger, and both apply in any order: the last one set wins, and `Shoryuken.logger` and `Shoryuken::Logging.logger` always return the same logger. `Shoryuken.logger = nil` now sets a null logger that writes to `/dev/null`; 7.0.0 to 7.0.4 stored `nil` and the reader fell back to the default logger, so logging continued to stdout. `shoryuken -L <logfile>` (or `logfile` in the configuration file) now always points the log at the file: it replaces any logger set or read before it, for example in a Rails initializer, as in 6.2.1. 7.0.0 to 7.0.4 kept the old logger when `Shoryuken.logger` had been read or set before the logfile was opened, so `-L` was ignored or lost to a logger set in a Rails initializer. A logger set in a `-r` file loads after `-L` and replaces it; 7.0.0 to 7.0.4 ignored `Shoryuken::Logging.logger=` in a `-r` file when `-v` was given, and the server kept logging to stdout. See [[Logging]].

With these settings at `true`, two sends of an identical body to a FIFO queue within the SQS 5-minute deduplication window are deduplicated, and SQS drops the second one. With `fifo_message_deduplication = false`, give a `message_deduplication_id` yourself or enable `ContentBasedDeduplication` on the queue; for ActiveJob, this is needed only when both settings are `false`. See [[FIFO Queues]].

For the full list of fixes, see the [CHANGELOG](https://github.com/ruby-shoryuken/shoryuken/blob/main/CHANGELOG.md).

## Upgrade Steps

### 1. Check Ruby and Rails Versions

Ensure you're running:

- Ruby 3.2.0 or higher
- Rails 7.2 or higher (if using Rails)

```shell
ruby -v
# Should show 3.2.0 or higher

bundle exec rails -v
# Should show 7.2.0 or higher
```

### 2. Update Gemfile

```ruby
gem 'shoryuken', '~> 7.0'
```

Shoryuken 7.0 requires `aws-sdk-sqs` 1.66.0 or later.

### 3. Update Dependencies

```shell
bundle update shoryuken aws-sdk-sqs
```

### 4. Check the AWS Config Section

Since 7.0.0, `shoryuken start` with `-C` passes the `aws` section of that file to `Aws::SQS::Client.new` when `Shoryuken.sqs_client` is not set; 6.x ignored it (see [AWS Config Section Now Applied](#aws-config-section-now-applied)). Check the file you pass with `-C`:

```shell
grep -n '^aws:' config/shoryuken.yml
```

If it matches, remove the section or keep only valid `Aws::SQS::Client` options, and check that `region` and `endpoint` there match your AWS SDK settings.

### 5. Update Error Handling

Search your codebase for error handling around Shoryuken operations:

```shell
# Find potential error handling that needs updating
grep -r "rescue ArgumentError" app/
grep -r "rescue RuntimeError" app/
grep -r "NonExistentQueue" app/
grep -r "NoSuchEndpointError" app/
grep -r "QueueDoesNotExist" app/
```

Update to use the new error classes from `Shoryuken::Errors`.

### 6. Fix FIFO Queue Delays (if applicable)

If using FIFO queues with ActiveJob, update any `retry_on` or `wait` configurations:

```ruby
# Before
retry_on SomeException, wait: 3.seconds

# After (for FIFO queues)
retry_on SomeException, wait: 0
```

### 7. Remove References to Shoryuken::Shutdown (if applicable)

Search for and remove any references:

```shell
grep -r "Shoryuken::Shutdown" app/
```

### 8. Update ActiveJob Require Paths (if applicable)

Search for requires of the old paths and replace them with the new ones (see [ActiveJob Require Paths Changed](#activejob-require-paths-changed)):

```shell
grep -r "shoryuken/extensions" app/ config/ lib/
```

### 9. Test Your Application

Run your test suite to identify any issues:

```shell
bundle exec rspec
# or
bundle exec rake test
```

Test in a staging environment before deploying to production.

### 10. Drain the ActiveJob Queues Before You Deploy

6.x and 7.0 cannot reliably process each other's ActiveJob messages (see [ActiveJob Wrapper Class Renamed](#activejob-wrapper-class-renamed)). Before you deploy 7.0:

1. Stop enqueuing ActiveJob jobs with 6.x.
2. Let the 6.x workers process the ActiveJob queues until they are empty, including delayed and in-flight messages.
3. Stop the 6.x workers, then deploy 7.0 to all workers and producers.

Do not run 6.x and 7.0 workers or producers side by side, for example in a rolling deploy. Before you roll back from 7.0 to 6.x, follow the same steps with the versions swapped.

### 11. Optional: Enable CurrentAttributes Persistence

If you want to use CurrentAttributes persistence:

```ruby
# config/initializers/shoryuken.rb
require 'shoryuken/active_job/current_attributes'
Shoryuken::ActiveJob::CurrentAttributes.persist('YourApp::Current')
```

### 12. Optional: Use Bulk Enqueuing

Update code that enqueues multiple jobs to use `perform_all_later` (Rails 7.1+):

```ruby
# Before
jobs.each { |args| MyJob.perform_later(args) }

# After
ActiveJob.perform_all_later(*jobs.map { |args| MyJob.new(args) })
```

## Need Help?

If you encounter issues during the upgrade:

1. Check the [GitHub Issues](https://github.com/ruby-shoryuken/shoryuken/issues) for known problems
2. Review the [full CHANGELOG](https://github.com/ruby-shoryuken/shoryuken/blob/main/CHANGELOG.md)
3. Join the discussion on GitHub or open a new issue

## Summary

Shoryuken 7.0 modernizes the codebase with Ruby 3.2+ and Rails 7.2+ support, introduces a cleaner error hierarchy, removes deprecated code, and adds powerful new features like bulk enqueuing and ActiveJob continuations. The upgrade should be straightforward for most applications, with the main action items being:

1. Upgrade Ruby to 3.2+ and Rails to 7.2+
2. Update error handling to use new error classes
3. Fix FIFO queue delay configurations (if applicable)
4. Drain the ActiveJob queues before you deploy 7.0

Happy upgrading!
