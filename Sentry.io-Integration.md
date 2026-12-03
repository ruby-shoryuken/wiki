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

`body` is a Hash only when the worker parses JSON (`body_parser: :json`, as Active Job jobs do). It is a String for a worker without a `body_parser` and an Array for a `batch: true` worker.
