If you use standard Shoryuken workers by `include Shoryuken::Worker`, and do not use ActiveJob, Shoryuken does not eager load the entire application. With `-R`, Rails eager loads only when its `config.eager_load` is true. Otherwise, use the `-r` option to require your workers when you start Shoryuken.

Example:

```shell
bundle exec shoryuken \
        -R \
        -P /var/app/containerfiles/pids/shoryuken.pid \
        -C /var/app/current/config/shoryuken.yml \
        -L /var/app/containerfiles/logs/shoryuken.log \
        -r /var/app/current/app/jobs \
        -d
```

Also check that the queue name in `shoryuken.yml` matches the worker's `shoryuken_options queue:`. When ActiveJob is not loaded, Shoryuken logs `No worker supplied for <queue>` at start for each queue that has no worker. `shoryuken check` reports the same message and exits with status 1 (see [[Check the configuration|Shoryuken options#check-the-configuration]]).

## What happens to the message

Shoryuken does not delete the message and does not call the exception handlers. The other queues keep processing. The message becomes visible again after the visibility timeout, and each receive logs `No worker found for <queue>` again. While no worker is found and the queue has a [redrive policy](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html), SQS moves the message to the dead-letter queue (DLQ) after `maxReceiveCount` receives. Without one, it comes back until the message retention period ends. After you fix the cause and restart Shoryuken, the next receive runs the worker. See [[Retrying a message]].
