Shoryuken's default logger level is `INFO`.

## Logging in application

```ruby
Shoryuken.logger.info("Info-level log message")
```

## Changing to DEBUG (verbose)

You can pass `-v` while starting Shoryuken.

```shell
shoryuken -v
```

`-v` sets the `DEBUG` level on the logger in place when the server starts: the default logger, the log file from `-L` or `logfile`, or a logger set in a Rails initializer. A logger you set in a `-r` file keeps its own level, so set `DEBUG` there yourself.

### Other levels

See [available levels](https://ruby-doc.org/3.4/stdlibs/logger/Logger/Severity.html).

```ruby
Shoryuken.logger.level = Logger::FATAL
```

## Logging to a file

```shell
shoryuken -L ./shoryuken.log
```

`-L` opens the log file after Rails boots. See [Using your own logger](#using-your-own-logger) for how it interacts with a logger you set yourself.

## Using your own logger

```ruby
Shoryuken.logger = Rails.logger
```

`Shoryuken.logger=` and `Shoryuken::Logging.logger=` set the same logger. Both apply in any order, and the last one set wins. `Shoryuken.logger = nil` sets a null logger that writes to `/dev/null`.

At startup the server boots Rails (`-R`), opens the log file (`-L` or `logfile` in the configuration file), then loads `-r` files, in that order. So the log file replaces a logger you set in a Rails initializer, and a logger you set in a `-r` file replaces it.

## Log format

The default formatter writes the UTC time, the process ID, the thread ID and the level. While a worker runs, each line also has `<worker>/<queue>/<message_id>`. `<worker>` is the worker class; for an Active Job job it is `ActiveJob/<job class>`. Text taken from a message has its control characters escaped (a newline shows as `\n`) and text longer than 200 characters cut to 200 and marked with `...`.

## AWS SDK log lines

Lines like `[Aws::SQS::Client 200 ...] receive_message(...)` come from the AWS SDK logger, not from Shoryuken. See [[Too many receive_message calls in the log]].
