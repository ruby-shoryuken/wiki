Shoryuken traps the `INT`, `TERM`, `USR1`, `TSTP` and `TTIN` signals.

| Signal | Effect | Process exits |
| -------- | -------- | --------------- |
| `TTIN` | Logs the backtraces of all threads | No |
| `TSTP` | Quiet: stops fetching; busy workers and the process keep running | No |
| `USR1` | Graceful stop, then exit | Yes |
| `TERM`, `INT` | Hard shutdown: kills busy workers after `timeout` | Yes |

When Shoryuken stops, a message that it has received but not started is made visible again at once, so another consumer can receive it.

A stop kills the workers that are still busy after `timeout` and makes their messages visible again at once too. A killed worker that still runs, for example in a blocking call or with interrupts masked, keeps its message in flight until the visibility timeout. Shoryuken waits up to 1 second for such a worker to stop, so the stop can end up to 1 second after `timeout`, plus the request that releases the messages.

When Shoryuken fails to make a message visible again, the message stays in flight until its visibility timeout. Shoryuken logs the failure as an error and the stop goes on. The log line is `Failed to release message <id>: <code>: <message>`, or `Failed to release <n> messages of <queue_url>: <error>` when the whole request fails.

`shoryuken start` traps these five signals again after it loads the application (Rails or the `-r` files). A handler that a gem or initializer sets for one of them while the application loads does not run: TERM and INT still stop Shoryuken as described below. For each replaced handler, Shoryuken logs a warning that names where the handler was defined, for example `TERM handler was replaced while loading the application (by <file>:<line>); Shoryuken restored its own`. For a handler without a source location, such as the String in `trap('TERM', 'IGNORE')`, the warning names the handler instead: `(with "IGNORE")`.

## TTIN

TTIN tells Shoryuken to log the backtraces of all threads in the process. Use it to find a hung or slow worker.

```shell
kill -TTIN [shoryuken_pid]
```

## TSTP

TSTP quiets Shoryuken: it stops fetching from SQS and fires the `quiet` event. Busy workers keep running, without a time limit, and the process stays up until TERM, INT or USR1 does the full stop.

Messages returned by a receive that is still running when TSTP arrives are made visible again at once, so another consumer can receive them. `Shoryuken.healthy?` stays `true` while the process is quiet.

```shell
kill -TSTP [shoryuken_pid]
```

## USR1

USR1 tells Shoryuken to shut down gracefully. It stops fetching from SQS and waits up to `timeout` for busy workers to finish.

Shoryuken exits with status 0 once the graceful stop ends. When Shoryuken sent USR1 to itself after a fatal dispatch error (see [[Health Checks]]), it exits with status 1, so a process supervisor sees a crash.

```shell
kill -USR1 [shoryuken_pid]
```

A hung worker cannot block a graceful stop (USR1).

Before the `timeout` window starts, a graceful stop waits for a running `ReceiveMessage` call to return. With [[Long Polling]], that call takes up to the long poll wait (`wait_time_seconds`, or the queue's `ReceiveMessageWaitTimeSeconds` when Shoryuken sends none).

## TERM

TERM tells Shoryuken to hard shutdown. Any processors that do not finish within `timeout` are hard terminated. TERM does not wait for a running `ReceiveMessage` call before the `timeout` starts: the call counts like a busy worker and is stopped when `timeout` ends. A TERM during a graceful stop (USR1) also kills busy workers after `timeout`, even while the graceful stop waits for a `ReceiveMessage` call. The default `timeout` is 8 seconds. See [[Shutdown|Deployment#shutdown]] for platform shutdown windows.

When a stop kills busy workers after `timeout`, Shoryuken logs a warning with their count, for example `Killing 2 busy workers after the 8s shutdown timeout`. When killed workers still run 1 second after the kill, it logs a warning for each processing group with such messages, for example `1 message(s) of killed workers still running in group default stay in flight until their visibility timeout`.

The `timeout` can be defined through the `-t` option or in the `-C shoryuken.yml` config by setting the `timeout: N` value.

```shell
kill -TERM [shoryuken_pid]
```

INT (for example Ctrl+C in a terminal) does the same as TERM.

## Lifecycle events

| Signal | Events fired |
| -------- | -------------- |
| `TSTP` | `quiet` |
| `USR1` | `quiet`, `shutdown`, `stopped` |
| `TERM`, `INT` | `shutdown`, `stopped` |

A `TSTP` quiet fires only `quiet`: the `shutdown` and `stopped` events run on the `USR1`, `TERM` or `INT` that does the full stop. `USR1` after a `TSTP` quiet does not fire `quiet` again; `TERM` and `INT` never fire it.

A signal that arrives after a stop has completed fires no events. For example, `TERM` after a completed `USR1` stop only exits the process: the `shutdown` and `stopped` handlers do not run again.

See [[Lifecycle Events]].
