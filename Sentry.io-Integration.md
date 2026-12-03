Add this to a Rails initializer, for example `config/initializers/shoryuken.rb`:

```ruby
# Shoryuken middleware to capture worker errors and send them to Sentry.io
module Shoryuken
  module Middleware
    module Server
      class SentryReporter
        def call(worker_instance, queue, sqs_msg, body)
          Sentry.with_scope do |scope|
            scope.set_tags(job: (body['job_class'] if body.is_a?(Hash)), queue:)
            scope.set_context(:message, body.is_a?(Hash) ? body : { body: body.inspect })
            
            Sentry.with_exception_captured do
              yield
            end
          end
        end
      end
    end
  end
end

Shoryuken.configure_server do |config|
  config.server_middleware do |chain|
    chain.add Shoryuken::Middleware::Server::SentryReporter
  end
end
```

For a `batch: true` worker, `body` is an Array, whatever the `body_parser`. For other workers, it is a Hash when `body_parser: :json` parses a JSON object (as for Active Job jobs), and a String with `body_parser: :text` or no `body_parser`.
