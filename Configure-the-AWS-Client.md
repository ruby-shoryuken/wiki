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

## Local SQS server

See [[Using a local mock SQS server]].
