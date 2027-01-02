Shoryuken has built in two polling strategies `WeightedRoundRobin` and `StrictPriority`, but you are free to extend it and use your own polling strategy in case you have a special need.

## WeightedRoundRobin

`WeightedRoundRobin` is the default polling strategy for all groups, it works as follows:

Given the configuration below:

```yaml
polling_strategy: WeightedRoundRobin # Not necessary, WRR is the default
queues:
  - [queue1, 8]
  - [queue2, 4]
  - [queue3, 1]
```

A queue weight starts at 1, and after every fetch returning messages, it gets increased one-by-one until it reaches the max weight. In this example, the max weight for `queue1` is 8. A fetch that returns no messages drops the weight back to 1.

Supposing all queues are full of messages, how it would look like:

1. fetches messages from `queue1`
2. fetches messages from `queue2`
3. fetches messages from `queue3`
4. fetches messages from `queue1`
5. fetches messages from `queue1`
6. fetches messages from `queue2`
7. fetches messages from `queue2`
8. fetches messages from `queue3`

If `delay` is configured:

```yaml
delay: 10
queues:
  - [queue1, 8]
  - [queue2, 4]
  - [queue3, 1]
```

When a fetch returns no messages, Shoryuken pauses the queue for `delay` seconds (default `0`). A FIFO queue can come back sooner: its pause ends when a message it returned before the pause finishes processing. With `delay: 0` there is no pause, but the weight reset still happens.

## StrictPriority

`StrictPriority` will cause Shoryuken to keep fetching messages from the highest priority queue until it returns no messages, it will then try the next highest priority queue, etc.

```yaml
polling_strategy: StrictPriority
queues:
  - [queue1, 3]
  - [queue2, 2]
  - [queue3, 1]
```

The queue weight sets the priority: the queue with the highest weight comes first.

While `queue1` has messages, Shoryuken will not try to fetch message from `queue2` or `queue3`.

`delay` is also supported for `StrictPriority`. With `delay` set to 0, Shoryuken does not pause empty queues: every iteration causes Shoryuken to try the queues in priority order, stopping once it finds a job.

## Custom polling strategy

Subclass `Shoryuken::Polling::BaseStrategy`. Shoryuken creates one instance per group with `new(queues, delay)`. `queues` holds each queue name once per unit of weight.

`initialize` must accept `(queues, delay)`; a `polling_strategy` that `new(queues, delay)` cannot build is rejected. Override `#next_queue` and `#messages_found`: `Shoryuken::Polling::BaseStrategy` defines both as stubs that raise `NotImplementedError`, so a subclass that does not override them passes `shoryuken check` and fails only when Shoryuken calls them. `#active_queues` is a third such stub: the dispatch loop calls it before each fetch, only to log the active queues at debug level, so a subclass without it raises `NotImplementedError` on every cycle at debug level and fetches nothing; at higher log levels it works. `shoryuken check` and `shoryuken start` report a rejected `polling_strategy` as a `[FAIL]` line and exit with status 1. In daemon mode with `-r` or `require`, `start` has already forked: the error goes to the log file (see [[Check the configuration|Shoryuken options#check-the-configuration]]).

```ruby
class MyStrategy < Shoryuken::Polling::BaseStrategy
  def initialize(queues, delay = nil)
    @queues = queues.uniq
    @delay = delay
  end

  # Return the next queue to fetch from, or nil to wait
  def next_queue
    Shoryuken::Polling::QueueConfiguration.new(@queues.first, {})
  end

  # Called after each fetch with the number of messages received
  def messages_found(queue, messages_found); end

  # Optional: called only for FIFO queues, when processing of a message
  # (or batch) ends, whether the worker succeeds or raises
  def message_processed(queue); end

  # Return the queues that are not paused
  def active_queues
    @queues
  end
end
```

If your strategy changes state that `message_processed` reads or writes, protect it with a lock of your own: `message_processed` runs on a worker thread, its calls can overlap with each other and with `next_queue` and `messages_found` in the group's dispatch loop, and Shoryuken puts no lock around these calls.

Set it by class name in `shoryuken.yml` (`polling_strategy: MyStrategy`), or pass the class to `Shoryuken.add_group('group1', 10, polling_strategy: MyStrategy)`.

Shoryuken adds the options hash of the `QueueConfiguration` that `next_queue` returns (the second argument of `QueueConfiguration.new`, `{}` in the example) to the SQS ReceiveMessage request for that fetch. In that request, the keys of this hash replace the same keys from [[Receive Message options]]. A `max_number_of_messages` in the hash can only lower the batch size. A `visibility_timeout` in the hash does not change the timeout that [[auto_visibility_timeout|Worker options#auto_visibility_timeout]] extends a message by: that timeout still comes from [[Receive Message options]], or else from the queue's `VisibilityTimeout`.

Put only ReceiveMessage parameters in the `QueueConfiguration` options, such as `wait_time_seconds` or `visibility_timeout`. Keep strategy data, such as a priority or a weight, in the strategy. Any other key makes every fetch fail, for example with `ArgumentError: unexpected value at params[:priority]`. After three retries this is a fatal dispatch error: the manager stops, and the `shoryuken` CLI process exits with status 1 (see [[Health Checks]]).
