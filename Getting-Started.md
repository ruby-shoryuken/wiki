## Prerequisites

Shoryuken requires:

- **Ruby 3.3+**
- **Rails 8.0 or 8.1** (for Rails/ActiveJob integration)
- **aws-sdk-sqs >= 1.66**

## Installation

Add Shoryuken to your Gemfile:

```ruby
gem 'shoryuken'
```

Run bundler:

```shell
bundle install
```

## AWS configuration

Shoryuken uses the AWS SDK for Ruby and its usual credential sources. You can also set the SQS client options under `aws` in the [configuration file](#configuration-file). See [[Configure the AWS Client]].

## Plain Ruby

### 1. Create a worker

```ruby
# hello_worker.rb
class HelloWorker
  include Shoryuken::Worker

  shoryuken_options queue: 'hello', auto_delete: true

  def perform(sqs_msg, name)
    puts "Hello, #{name}"
  end
end
```

Shoryuken calls `perform` with two arguments: the `Shoryuken::Message` and the message body. A [[batch|Worker options#batch]] worker gets `perform(sqs_msgs, bodies)`. `shoryuken check` fails for a worker of a configured queue whose `perform` cannot take them (see [[Check the configuration|Shoryuken options#check-the-configuration]]).

### 2. Create a queue

```shell
bundle exec shoryuken sqs create hello
```

### 3. Start Shoryuken

```shell
bundle exec shoryuken -q hello -r ./hello_worker.rb
```

### 4. Enqueue a message

```ruby
require 'shoryuken'
require_relative 'hello_worker'

HelloWorker.perform_async('Ken')
```

## Rails

### 1. Create a job

```ruby
# app/jobs/hello_job.rb
class HelloJob < ActiveJob::Base
  queue_as 'hello'

  def perform(name)
    puts "Hello, #{name}"
  end
end
```

### 2. Create a queue

```shell
bundle exec shoryuken sqs create hello
```

### 3. Configure the queue adapter

```ruby
# config/application.rb
module YourApp
  class Application < Rails::Application
    config.active_job.queue_adapter = :shoryuken
  end
end
```

By default, a new Rails 8 app sets `config.active_job.queue_adapter = :solid_queue` and `config.solid_queue.connects_to = { database: { writing: :queue } }` in `config/environments/production.rb`. The `queue_adapter` line wins over the setting in `config/application.rb`: in production, jobs go to Solid Queue, not to SQS. Delete both lines to use Shoryuken in every environment. Also remove `SOLID_QUEUE_IN_PUMA` from `config/deploy.yml`: a new Rails 8 app sets it there and `config/puma.rb` starts Solid Queue when it is set. With no `connects_to` line, Solid Queue does not find its tables and Puma stops.

### 4. Start Shoryuken

```shell
bundle exec shoryuken -q hello -R
```

The `-R` flag loads your Rails application. For middleware and other settings, see the initializer in [[Rails Integration Active Job]].

### 5. Enqueue a message

```ruby
HelloJob.perform_later('Ken')
```

## Configuration file

For more complex setups, create a configuration file:

```yaml
# config/shoryuken.yml
concurrency: 25
delay: 0
queues:
  - [default, 1]
  - [high_priority, 2]
aws:
  region: us-east-1
```

The options under `aws` build the SQS client. A process that enqueues messages, such as your Rails app, reads them from `config/shoryuken.yml` too, so it needs no client setup of its own. See [[aws|Shoryuken options#aws]].

Start Shoryuken with the configuration file:

```shell
bundle exec shoryuken -R -C config/shoryuken.yml
```

To validate the configuration, the queues and the workers without starting to process, run `shoryuken check` with the same options:

```shell
bundle exec shoryuken check -R -C config/shoryuken.yml
```

It prints `Configuration OK` and exits with status 0. On a problem it exits with status 1, and for the failures listed in [[Check the configuration|Shoryuken options#check-the-configuration]] it prints `[FAIL]` with the problem to stderr. With `-R`, it also logs a warning when the total concurrency is larger than the ActiveRecord connection pool; that warning does not fail the check (see [[concurrency|Shoryuken options#concurrency]]).

See [[Shoryuken options]] for all available configuration options.
