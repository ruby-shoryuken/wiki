Shoryuken fires process lifecycle events at startup, when it quiets and shuts down, and during processing:

```ruby
Shoryuken.configure_server do |config|
  config.on(:startup) do
    # called when it's about to start fetching messages, after validating queues, params etc
  end

  config.on(:quiet) do
    # called when the process quiets: kill -TSTP, or kill -USR1 unless a TSTP fired it already
  end

  config.on(:dispatch) do |event|
    # called every time it tries to fetch messages from SQS
    # event[:queue_name] is the queue it fetches from
  end

  config.on(:utilization_update) do |event|
    # called when a processing group starts and when its number of busy processors changes
    # event[:group], event[:max_processors], event[:busy_processors], event[:sequence_number]
  end

  config.on(:shutdown) do
    # called when shutting down
  end

  config.on(:stopped) do
    # called after executor stopped
  end
end
```

Each handler receives one Hash argument. It is empty for `startup`, `quiet`, `shutdown` and `stopped`.

Which events a signal fires is listed in [[Signals]].

## Several handlers for one event

You can register more than one handler for an event. Shoryuken calls them in the order you registered them, except `quiet` and `shutdown`, which call them in reverse order.

An error raised by a handler is logged as a warning and does not stop the other handlers.

`config.on` raises `Shoryuken::Errors::InvalidEventError` when the event name is not a Symbol or not one of the events above.

## `on_start` and `on_stop`

Shoryuken also has `on_start` and `on_stop` (`Shoryuken.on_start { ... }`, or `config.on_start { ... }` inside `configure_server`). Prefer `config.on(:startup)` and `config.on(:shutdown)`, the same API as the other events. `on_start` and `on_stop` differ from `config.on`:

- Each keeps one block. A second call replaces the first.
- The block gets no argument.
- The `on_start` block runs just before the `startup` handlers. The `on_stop` block runs just before the `shutdown` handlers.
- If the `on_start` block raises, the error is not caught: the `startup` handlers do not run and Shoryuken does not start. If the `on_stop` block raises, Shoryuken logs the error and the shutdown goes on.

## Utilization example

The `:utilization_update` events of one group can arrive out of order. Within a group, a higher `event[:sequence_number]` means a newer `event[:busy_processors]`: a listener that tracks the busy count keeps the event with the highest number it sees for a group and drops the ones with a lower number. Shoryuken does not filter the events itself. The numbers are unique and increasing per process and shared by all groups, so a group's numbers can have gaps; numbers from different processes are not comparable.

Handlers run on the thread that changed the busy count: the group's dispatch loop when it hands a message to a worker or takes it back, or a worker thread when a job ends, even when the worker is killed at shutdown. The group's start fires the event once too, on the thread that started the group. Several calls can run at the same time, and handlers are process-wide, so events from different groups can overlap too; any state that handlers change needs protection, with a lock as in the example below:

```ruby
Shoryuken.configure_server do |config|
  last_sequence = Hash.new(0)
  lock = Mutex.new

  config.on(:utilization_update) do |event|
    lock.synchronize do
      next if event[:sequence_number] <= last_sequence[event[:group]]

      last_sequence[event[:group]] = event[:sequence_number]
      utilization = event[:busy_processors].to_f / event[:max_processors]
      Shoryuken.logger.info "#{event[:group]} utilization: #{(utilization * 100).round}%"
    end
  end
end
```
