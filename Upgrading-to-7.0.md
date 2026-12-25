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

**Action Required:** If you are using Ruby 3.1 or older, you must upgrade to Ruby 3.2+ or remain on Shoryuken 6.x.

**Note:** Shoryuken 7.0.x supports Ruby 3.2. Shoryuken 8.0 requires Ruby 3.3.0 or higher (see [[Minimum Ruby version|Upgrading to 8.0#minimum-ruby-version-330]]). On Ruby 3.2, upgrade Ruby or stay on Shoryuken 7.0.x.

### Minimum Rails Version: 7.2

**Breaking:** Shoryuken 7.0 requires Rails 7.2 or higher. Rails 7.0 (April 2025) and 7.1 (October 2025) reached end-of-life.

**Supported Rails versions:**

- Rails 7.2
- Rails 8.0
- Rails 8.1

**Action Required:** If you are using Rails 7.1 or older, you must upgrade to Rails 7.2+ or remain on Shoryuken 6.x.

**Note:** Shoryuken 7.0.x supports Rails 7.2. Shoryuken 8.0 supports Rails 8.0 and 8.1 (see [[Minimum Rails version|Upgrading to 8.0#minimum-rails-version-80]]). On Rails 7.2, upgrade Rails or stay on Shoryuken 7.0.x.

## Breaking Changes

### New Error Class Hierarchy

**Breaking:** Generic Ruby exceptions (`ArgumentError`, `RuntimeError`) have been replaced with domain-specific error classes under the `Shoryuken::Errors` module. For a queue that does not exist, `Shoryuken::Errors::QueueNotFoundError` replaces the AWS SDK errors `Aws::SQS::Errors::NonExistentQueue` and `Aws::Errors::NoSuchEndpointError`, which 6.x re-raised. Since 8.0 it also replaces `Aws::SQS::Errors::QueueDoesNotExist` (see [[QueueNotFoundError for QueueDoesNotExist|Upgrading to 8.0#queuenotfounderror-for-queuedoesnotexist]]).

#### New Error Classes

All Shoryuken errors now inherit from `Shoryuken::Errors::BaseError`:

- `Shoryuken::Errors::QueueNotFoundError` - Raised when a queue does not exist or is inaccessible
- `Shoryuken::Errors::InvalidConfigurationError` - Raised for configuration validation failures
- `Shoryuken::Errors::InvalidWorkerRegistrationError` - Raised for worker registration conflicts
- `Shoryuken::Errors::InvalidPollingStrategyError` - Raised for invalid polling strategy configuration
- `Shoryuken::Errors::InvalidEventError` - Raised for invalid lifecycle event names
- `Shoryuken::Errors::InvalidDelayError` - Raised by `perform_in` and `perform_at` when a delay exceeds the SQS 15-minute maximum. In 7.0.0 to 7.0.4 the ActiveJob adapter raises a `RuntimeError` for this; since 8.0 it raises `Shoryuken::Errors::InvalidDelayError` (see [[ActiveJob delays over 15 minutes raise InvalidDelayError|Upgrading to 8.0#activejob-delays-over-15-minutes-raise-invaliddelayerror]])
- `Shoryuken::Errors::FifoDelayNotSupportedError` - Raised when a delay is used with a FIFO queue: by the ActiveJob adapter since 7.0.1, by `perform_in` and `perform_at` since 8.0 (see [[Raw perform_in and perform_at delays|Upgrading to 8.0#raw-perform_in-and-perform_at-delays]])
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

`QueueNotFoundError` is not an AWS SDK error, so a 6.x `rescue Aws::SQS::Errors::NonExistentQueue` or `rescue Aws::Errors::NoSuchEndpointError` no longer catches it. Since 8.0, a `rescue Aws::SQS::Errors::QueueDoesNotExist` no longer catches it either (see [[QueueNotFoundError for QueueDoesNotExist|Upgrading to 8.0#queuenotfounderror-for-queuedoesnotexist]]).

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

**Breaking:** Using `delay` with FIFO queues now raises an error. In 7.0.0 it is an `ArgumentError`. Since 7.0.1 it is `Shoryuken::Errors::FifoDelayNotSupportedError` ([#957](https://github.com/ruby-shoryuken/shoryuken/pull/957)). This check is in the ActiveJob adapter; `perform_in` and `perform_at` have it since 8.0 (see [[Raw perform_in and perform_at delays|Upgrading to 8.0#raw-perform_in-and-perform_at-delays]]).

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

**Action Required:** This should not affect most users, as these were internal APIs. If you were relying on Shoryuken adding these methods to core classes, you will need to:

1. Use ActiveSupport directly if you need these methods globally
2. Use Shoryuken's utility methods directly:

   ```ruby
   Shoryuken::Helpers::HashUtils.deep_symbolize_keys(my_hash)
   Shoryuken::Helpers::StringUtils.constantize('MyClass')
   ```

### Concurrent-Ruby Replaced

**Breaking:** Internal concurrent data structures from `concurrent-ruby` have been replaced with pure Ruby implementations.

This is mostly an internal change, but if you were directly accessing these internal structures, they have been replaced:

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

- Automatically batches jobs in groups of 10 (SQS limit); since 8.0 ([#1164](https://github.com/ruby-shoryuken/shoryuken/pull/1164)), a batch also holds up to 1 MiB in total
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
4. Sends a resume time in the past with delay 0, so the job is delivered at once (since 8.0; 7.0.0 to 7.0.4 send the negative delay, which SQS rejects with `Aws::SQS::Errors::InvalidParameterValue`)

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

The 7.0.x patch releases are bug-fix releases. They also add the opt-in settings and options below, whose defaults keep the 7.0.0 behavior. One change is not opt-in: since 7.0.1 the FIFO delay error is `Shoryuken::Errors::FifoDelayNotSupportedError` instead of `ArgumentError`, so a `rescue ArgumentError` written for 7.0.0 no longer catches it. Rescue `Shoryuken::Errors::FifoDelayNotSupportedError` (or `Shoryuken::Errors::BaseError`) instead. The changes that follow 7.0.4 ship in 8.0; see [[Upgrading to 8.0]].

- **7.0.1:** The `non_retryable_exceptions` worker option deletes a message at once when the worker raises one of the listed exceptions, instead of retrying it ([#958](https://github.com/ruby-shoryuken/shoryuken/pull/958)). See [[Worker options]].
- **7.0.1:** The FIFO delay error is now `Shoryuken::Errors::FifoDelayNotSupportedError` (see [FIFO Queue Delay Validation](#fifo-queue-delay-validation)).
- **7.0.2:** A custom polling strategy can be set per processing group with `Shoryuken.add_group(group, concurrency, polling_strategy: MyStrategy)`. See [[Polling strategies]].
- **7.0.3:** `Shoryuken.active_job_fifo_message_deduplication = false` stops the ActiveJob adapter from generating its own `message_deduplication_id` (a hash of the body without `job_id` and `enqueued_at`) for FIFO queues. Default: `true`.
- **7.0.4:** `Shoryuken.fifo_message_deduplication = false` stops `perform_async`, `Queue#send_message` and `Queue#send_messages` from generating a `message_deduplication_id` (a SHA-256 of the body) for FIFO queues. Default: `true`.

With these settings at `true`, two sends of an identical body to a FIFO queue within the SQS 5-minute deduplication window are deduplicated, and SQS drops the second one. With `fifo_message_deduplication = false`, give a `message_deduplication_id` yourself or enable `ContentBasedDeduplication` on the queue; for ActiveJob, this is needed only when both settings are `false`. See [[FIFO Queues]].

For the full list of fixes, see the [CHANGELOG](https://github.com/ruby-shoryuken/shoryuken/blob/main/CHANGELOG.md).

## Upgrade Steps

### 1. Check Ruby and Rails Versions

Ensure you are running:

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
