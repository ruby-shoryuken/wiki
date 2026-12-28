Shoryuken is a super-efficient AWS SQS thread-based message processor for Ruby.

**Requirements:** Ruby 3.3+ | Rails 8.0 or 8.1 (for ActiveJob) | aws-sdk-sqs >= 1.66

## Getting started

- [[Getting Started]] - Installation and basic setup
- [[How Shoryuken works]] - How Shoryuken fetches, processes and retries messages
- [[Configure the AWS Client]] - AWS credentials configuration
- [[Complete Shoryuken Setup for Rails]] - Rails integration walkthrough

## Rails & ActiveJob

- [[Rails Integration Active Job]] - ActiveJob adapter setup and usage
- [[CurrentAttributes]] - Carry Rails CurrentAttributes into jobs
- [[Bulk Enqueuing]] - `ActiveJob.perform_all_later` with SQS batches
- [[ActiveJob Continuations]] - Resume long jobs after a shutdown (Rails 8.1+)

## Workers & queues

- [[Worker options]] - Worker configuration (`shoryuken_options`)
- [[Shoryuken options]] - Global configuration and CLI options
- [[Configuration reference]] - Every setting with its default and where to set it
- [[Processing Groups]] - Group queues with separate concurrency
- [[FIFO Queues]] - FIFO queue support and configuration
- [[Queue URL]] - Configure queues by URL
- [[Multiple ways of configuring queues in Shoryuken]] - Queue configuration options
- [[Worker registry]] - Custom worker registration

## Message handling

- [[Sending a message]] - Enqueuing messages and jobs
- [[Retrying a message]] - Retry strategies and exponential backoff
- [[SNS to SQS Fan out]] - Process messages that an SNS topic sends to SQS queues
- [[Middleware]] - Server and client middleware for cross-cutting concerns
- [[Large payloads]] - Offload payloads larger than the SQS limit to S3
- [[Fibers Async]] - Send messages from fibers and run Async inside jobs
- [[Lifecycle Events]] - Hooks for startup, shutdown and other events
- [[Scheduled Jobs]] - Recurring jobs with AWS services

## Polling

- [[Polling strategies]] - WeightedRoundRobin and StrictPriority
- [[Long Polling]] - Reduce SQS costs with long polling
- [[Receive Message options]] - Fine-tune SQS receive parameters

## Operations

- [[Deployment]] - Heroku, Capistrano, OpsWorks, Elastic Beanstalk and systemd
- [[AWS Beanstalk Config]] - Run Shoryuken on Elastic Beanstalk
- [[Signals]] - Process control signals (TTIN, TSTP, USR1, TERM, INT)
- [[Health Checks]] - `Shoryuken.healthy?` for liveness checks
- [[Amazon SQS IAM Policy for Shoryuken]] - IAM permissions
- [[Shoryuken SQS CLI]] - `shoryuken sqs` commands to list, dump, move and manage queues
- [[Shoryuken Serverless - SQS as an Event Source for Lambdas]]

## Monitoring & logging

- [[Logging]] - Configure logging and log levels
- [[Sentry.io Integration]] - Error tracking with Sentry
- [[Honeybadger Integration]] - Error tracking with Honeybadger

## Testing & development

- [[Testing]] - Test strategies for Shoryuken workers
- [[Shoryuken Inline adapter]] - Synchronous execution for testing
- [[Using a local mock SQS server]] - Local development without real SQS
- [[Enable hot reload for rails dev environment]] - Development auto-reload

## Migration & upgrade

- [[Upgrading to 8.0]] - Upgrading to Shoryuken 8.0
- [[Upgrading to 7.0]] - Upgrading to Shoryuken 7.0
- [[From Sidekiq to Shoryuken]] - Migration guide from Sidekiq
- [[Best Practices]] - Idempotency and reliability patterns

## Troubleshooting

- [[FAQ]] - Answers to common questions
- [[ERROR No worker found for queue]]
- [[Too many receive_message calls in the log]]

## Quick links

- [GitHub Repository](https://github.com/ruby-shoryuken/shoryuken)
- [RubyGems](https://rubygems.org/gems/shoryuken)
- [CHANGELOG](https://github.com/ruby-shoryuken/shoryuken/blob/main/CHANGELOG.md)
