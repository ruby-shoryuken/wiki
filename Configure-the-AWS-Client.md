There are a few ways to configure the AWS client:

- Ensure the `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` env vars are set.
- Create a `~/.aws/credentials` file.
- Set `Aws.config[:credentials]` or `Shoryuken.sqs_client = Aws::SQS::Client.new(...)` from Ruby code (e.g. in a Rails initializer)
- Use the Instance Profiles feature. The IAM role of the targeted machine must have an adequate SQS Policy.

You can read about these in more detail [here](https://docs.aws.amazon.com/sdk-for-ruby/v3/api/Aws/SQS/Client.html).

## Setting the SQS client in Ruby

`configure_server` runs only in the Shoryuken process and `configure_client` only outside it, so set the client in both when your web process also enqueues messages:

```ruby
# config/initializers/shoryuken.rb
sqs_client = Aws::SQS::Client.new(region: 'us-east-1')

Shoryuken.configure_server do |config|
  config.sqs_client = sqs_client
end

Shoryuken.configure_client do |config|
  config.sqs_client = sqs_client
end
```

Without `sqs_client`, Shoryuken builds `Aws::SQS::Client.new` with the options under `aws` in the configuration file, also in a process started without `-C` that does not set `Shoryuken.options[:aws]`, such as a web process that enqueues jobs or `shoryuken sqs`. See [[aws|Shoryuken options#aws]] for which file each process reads. A key set in the file wins over the AWS SDK settings (`AWS_REGION`, `AWS_ENDPOINT_URL_SQS`, `~/.aws/config`). To keep the SDK settings, remove those keys from the file, or set `Shoryuken.sqs_client` in a process that runs your app code. `shoryuken sqs` does not use `Shoryuken.sqs_client`: give it another file with `-C`.

## Retries of the AWS SDK

The AWS SDK retries failed SQS calls before Shoryuken sees the error. With `aws-sdk-core` 3.267.0 or later the default [retry mode](https://docs.aws.amazon.com/sdkref/latest/guide/feature-retry-behavior.html) is `standard`; older versions use `legacy`. Current `aws-sdk-sqs` releases require a core version with that default, and Shoryuken accepts any `aws-sdk-sqs` >= 1.66.0. Shoryuken sets no `retry_mode`, `max_attempts` or `retry_limit` of its own: the SDK default applies. See the [aws-sdk-core changelog](https://github.com/aws/aws-sdk-ruby/blob/version-3/gems/aws-sdk-core/CHANGELOG.md) for the change.

What `standard` changes for a Shoryuken process:

- A failed call makes at most 3 attempts with a short backoff, not 4 attempts over about 2.1 seconds. When each attempt fails at once (a DNS failure, a refused connection), the call raises after about 0.1 seconds instead of about 2.1 seconds.
- All threads share one retry quota, because Shoryuken uses one SQS client per process. After about 35 failed retries in a row (about 100 throttling ones) the SDK stops retrying until calls succeed.
- When SQS is unreachable and each attempt fails at once, the process exits sooner: the fatal dispatch error that stops the manager comes after about 6 seconds of fetch retries, not about 14 (see [[Health Checks]]).
- A brief SQS error fails more enqueues: an error that `legacy` retried through fails under `standard`. `send_message`, `perform_async` and the `:shoryuken` adapter raise. On `ShoryukenConcurrentSendAdapter` a failed `perform_later` goes to the adapter's error handler instead (by default a log line, and the job is not sent); `perform_all_later` raises as with `:shoryuken`. See [[Rails Integration Active Job]].
- A failed delete (`auto_delete`, `delete_message_batch`) raises and the message runs again after its visibility timeout: a duplicate, not a loss.
- With [[auto_visibility_timeout|Worker options#auto_visibility_timeout]], a brief SQS error can make the extend fail, so the message can become visible while the job still runs (a duplicate).
- A brief SQS error can also make the read of the visibility timeout fail; the job still runs, but with [[auto_visibility_timeout|Worker options#auto_visibility_timeout]] the message's visibility is not extended, so it can become visible while the job still runs (a duplicate).

To use `legacy` instead, set `retry_mode` like any other client option:

```yaml
# config/shoryuken.yml
aws:
  retry_mode: legacy
```

You can also set the client as described [above](#setting-the-sqs-client-in-ruby): `Aws::SQS::Client.new(retry_mode: 'legacy')`. Or set the `AWS_RETRY_MODE` env var. A key under `aws:` wins over the env var and `~/.aws/config`, as above. To change the number of attempts instead, set `max_attempts` (default 3) the same way: in the `aws` section, as a client option, or with the `AWS_MAX_ATTEMPTS` env var.

## Local SQS server

See [[Using a local mock SQS server]].
