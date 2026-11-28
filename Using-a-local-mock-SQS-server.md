It is possible to configure Shoryuken to use a local mock SQS server implementation in place of Amazon's real SQS. This is useful, for example, when doing local development without an Internet connection.

This guide shows two such servers: [ElasticMQ](https://github.com/softwaremill/elasticmq), which Shoryuken's own integration tests use, and [`moto`](https://github.com/spulec/moto).

## ElasticMQ

Shoryuken's repository runs ElasticMQ with this `docker-compose.yml`:

```yaml
services:
  elasticmq:
    image: softwaremill/elasticmq-native:1.7.1
    container_name: elasticmq
    ports:
      - "9324:9324"
```

Point the SQS client at it. The credentials are placeholders, as in Shoryuken's test setup:

```ruby
sqs_client = Aws::SQS::Client.new(
  region: 'us-east-1',
  endpoint: 'http://localhost:9324',
  access_key_id: 'fake',
  secret_access_key: 'fake'
)

Shoryuken.configure_server { |config| config.sqs_client = sqs_client }
Shoryuken.configure_client { |config| config.sqs_client = sqs_client }
```

Or set the same options under `aws` in `config/shoryuken.yml`. Then the Shoryuken process, a process that enqueues messages and `shoryuken sqs` all use them, unless the process sets `Shoryuken.sqs_client` or `Shoryuken.options[:aws]`, or loads another file with `-C`. See [[aws|Shoryuken options#aws]].

```yaml
aws:
  region: us-east-1
  endpoint: http://localhost:9324
  access_key_id: fake
  secret_access_key: fake
```

## moto

### Install and run `moto` stand alone server mode

[Install moto](https://github.com/spulec/moto#stand-alone-server-mode) with:

```shell
pip install moto[server]
```

To run it:

```shell
moto_server sqs -p 4576 -H localhost
```

### Configure Shoryuken to use `moto`

Set the `endpoint` of the SQS client to your local `moto` instance. We'll also have to disable MD5 checks from `send_message*` calls in the AWS SDK.

#### Configure Client

```ruby
Shoryuken.configure_client do |config|
  config.sqs_client = Aws::SQS::Client.new(
    region: ENV["AWS_REGION"],
    access_key_id: ENV["AWS_ACCESS_KEY_ID"],
    secret_access_key: ENV["AWS_SECRET_ACCESS_KEY"],
    endpoint: 'http://localhost:4576',
    verify_checksums: false
  )
end
```

#### Configure Server

```ruby
Shoryuken.configure_server do |config|
  config.sqs_client = Aws::SQS::Client.new(
    region: ENV["AWS_REGION"],
    access_key_id: ENV["AWS_ACCESS_KEY_ID"],
    secret_access_key: ENV["AWS_SECRET_ACCESS_KEY"],
    endpoint: 'http://localhost:4576',
    verify_checksums: false
  )
end
```

## Running SQS commands locally

`shoryuken sqs` uses the `endpoint` under `aws` in `config/shoryuken.yml`, or in the file given with `-C`. To use another endpoint, pass `--endpoint` to the command:

```shell
shoryuken sqs ls --endpoint=http://localhost:4576
```

To set it for every `sqs` command, set the `SHORYUKEN_SQS_ENDPOINT` environment variable, for example `SHORYUKEN_SQS_ENDPOINT=http://localhost:4576`. Both win over the `endpoint` in the file. See [[Shoryuken SQS CLI]].
