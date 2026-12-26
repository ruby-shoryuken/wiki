Shoryuken supports ActiveJob Continuations (Rails 8.1+). A continuable job runs in steps. When the worker shuts down, the job stops at its next checkpoint and is enqueued again, and the new run resumes where it stopped. A checkpoint is a `step.set!`, `step.advance!` or `step.checkpoint!` call inside a step, or the start of the next step. For the job API, see Rails PR [#55127](https://github.com/rails/rails/pull/55127) and the Rails guides.

## What Shoryuken provides

Rails asks the queue adapter whether the worker is shutting down. The Shoryuken adapter answers with `stopping?`, which is `true` once the launcher of the `shoryuken` CLI starts to stop: after `USR1`, `TERM` or `INT` (see [[Signals]]). `TSTP` does not set it: a continuable job runs on past its checkpoints. With a `Shoryuken::Launcher` that you start yourself inside another process, `stopping?` is always `false`: jobs never stop at a checkpoint. When that launcher stops, a busy job is killed at `timeout` and its message becomes visible again at once. A job that does not stop when killed, for example one waiting in a blocking call, keeps its message hidden until the visibility timeout. When Shoryuken fails to make the message visible again, the message also stays hidden until its visibility timeout. The job then runs again from that message, so the steps it finished since that message was sent run again.

When the job is enqueued again to resume, the adapter sends it like any other job. A resume time in the past is delivered at once. The resume keeps the `message_group_id` and the custom `message_attributes` of the message the job was received from, but not its `message_deduplication_id` (see [[Set SQS SendMessage parameters with .set|Rails Integration Active Job#set-sqs-sendmessage-parameters-with-set]]).

## Things to keep in mind

- The job must reach a checkpoint within the shutdown time. With `TERM`, `INT` and `USR1`, busy workers are killed after `timeout` seconds (see [[Shoryuken options]]). Keep the time between two checkpoints shorter than that.
- With `ShoryukenConcurrentSendAdapter`, the resume is sent in the background, and Shoryuken has already deleted the message the job was received from. The resume send shares `timeout` with the busy workers (see [[Active Job Queue Adapters|Rails Integration Active Job#active-job-queue-adapters]]). If the job stops at a checkpoint close to `timeout` and the time runs out before the send finishes, Shoryuken logs `Timed out draining in-flight ActiveJob sends; some may not have been delivered`, the resume is never sent, and the job is lost. With the `:shoryuken` adapter, the worker is killed in the same case and the job runs again from its message.
- SQS limits a delay to 15 minutes. A `resume_options` wait over 900 seconds raises `Shoryuken::Errors::InvalidDelayError` in the worker. Shoryuken does not delete the message, so the job runs again from its first step on each receive, as with [[retry_on waits over 15 minutes|Rails Integration Active Job#retry_on-waits-over-15-minutes]].
- On a FIFO queue, a resume with a delay raises `Shoryuken::Errors::FifoDelayNotSupportedError`, because FIFO queues do not support per-message delays (see [[Rails Integration Active Job]]). By default, Rails resumes a job with `wait: 5.seconds`, so on a FIFO queue every resume raises. SQS then delivers the message again after the visibility timeout, and the job starts again from its first step: the steps that finished run again. For jobs on FIFO queues, resume without a delay:

  ```ruby
  class ImportJob < ApplicationJob
    include ActiveJob::Continuable

    self.resume_options = { wait: 0 }
  end
  ```

- A job that runs again from its message does so because SQS delivers that message again. With a redrive policy, SQS moves the message to a dead-letter queue after `maxReceiveCount` receives instead, and the job does not run again (see [[Retrying a message]]).
