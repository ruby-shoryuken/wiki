This guide sets up Shoryuken with ActiveJob in a Rails 8.0 or 8.1 application.

## Create SQS queue

Login to your Amazon AWS Console and go to SQS to create the queue or use the Shoryuken CLI.

```shell
shoryuken sqs create QUEUE-NAME
```

See `shoryuken sqs help create`.

## Install gem

```ruby
gem 'shoryuken'
```

**Note:** `aws-sdk-sqs` is a dependency of `shoryuken`. The full `aws-sdk` gem is not necessary.

## Configure your rails application to use Shoryuken

```ruby
# config/application.rb
module YourRailsApp
  class Application < Rails::Application
    config.active_job.queue_adapter = :shoryuken
  end
end
```

By default, a new Rails 8 app sets `config.active_job.queue_adapter = :solid_queue` and `config.solid_queue.connects_to = { database: { writing: :queue } }` in `config/environments/production.rb`. The `queue_adapter` line wins over the setting in `config/application.rb`: in production, jobs go to Solid Queue, not to SQS. Delete both lines to use Shoryuken in every environment. Also remove `SOLID_QUEUE_IN_PUMA` from `config/deploy.yml`: a new Rails 8 app sets it there and `config/puma.rb` starts Solid Queue when it is set. With no `connects_to` line, Solid Queue does not find its tables and Puma stops. If you remove the `solid_queue` gem, a leftover `config.solid_queue.connects_to` line makes the app fail to boot and a leftover `SOLID_QUEUE_IN_PUMA` makes Puma fail to start.

## Create your job

```ruby
# app/jobs/your_job.rb
class YourJob < ApplicationJob
  queue_as 'name_of_your_sqs_queue'

  def perform(resource_id)
    resource   = Resource.find(resource_id)
    # perform your task on resource ...
  end
end
```

Trigger your job where required:

```ruby
YourJob.perform_later(resource.id)
```

## Configure shoryuken.yml

Make sure it's located in `config/shoryuken.yml`. This will be used by the worker to consume and process the messages sent to the queue in SQS.

```yaml
concurrency: 15  # keep the database pool (max_connections or pool) at least this large
queues:
  - [name_of_your_queue_in_sqs, 1]
  - [<%= ENV['OTHER_QUEUE'] %>, 1]
```

A new Rails app sets the pool to `RAILS_MAX_THREADS`, or 5 when it is not set, so raise it in `config/database.yml`. See [[concurrency|Shoryuken options#concurrency]].

You can use [dotenv](https://github.com/bkeepers/dotenv) to setup your environment variables.

The number `1` above after the queue name is the queue weight, please refer to [[Polling strategies]] for more information.

## Configure AWS credentials

See [[Configure the AWS Client]] and [[Amazon SQS IAM Policy for Shoryuken]].

## Run the following command to start consuming the SQS queue

```shell
bundle exec shoryuken -R -C config/shoryuken.yml
```
