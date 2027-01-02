The `shoryuken sqs` commands manage SQS queues from the command line. To list them, run `shoryuken help sqs`.

| Command | Effect |
| --------- | -------- |
| `ls [QUEUE-NAME-PREFIX]` | Lists queues |
| `dump QUEUE-NAME` | Writes the messages of a queue to a JSON lines file |
| `requeue QUEUE-NAME PATH` | Sends the messages of a dump file to a queue |
| `mv QUEUE-NAME-SOURCE QUEUE-NAME-TARGET` | Moves messages from one queue to another |
| `purge QUEUE-NAME` | Deletes the messages in a queue |
| `create QUEUE-NAME` | Creates a queue |
| `delete QUEUE-NAME` | Deletes a queue |

An unknown command, an unknown option or an extra argument prints an error, for example `Could not find command "bogus"`, `Unknown switches "--bogus"` or `ERROR: "shoryuken sqs ls" was called with arguments ["a", "b"]`, and exits with status 1. See [[CLI options|Shoryuken options#cli-options]] in [[Shoryuken options]].

The commands print their `[FAIL]` lines to stderr, in red when stderr is a terminal, unless `NO_COLOR` is set (not empty) or `TERM` is `dumb`.

## Queue names and the endpoint

The commands take a queue name, not a queue URL. Shoryuken looks up the URL of the name. In `dump`, `requeue`, `mv`, `purge` and `delete`, an unknown name fails with `[FAIL] The specified queue <name> does not exist` and exit status 1, on SQS and on ElasticMQ.

Put `--` before a queue name that starts with `-`, as in `shoryuken sqs purge -- -queue`.

`-e`/`--endpoint` sets the SQS endpoint for every command, over the `endpoint` in the [config file](#the-config-file). Its default is the `SHORYUKEN_SQS_ENDPOINT` environment variable. See [[Using a local mock SQS server]].

Put `-e`/`--endpoint` and `-C`/`--config` after the command, as in `shoryuken sqs ls -e URL`. Before the command, they fail with `Options must follow the command:` and the command in the correct order, and exit with status 1. For example, `shoryuken sqs -e URL ls prefix` fails with `Options must follow the command: shoryuken sqs ls prefix -e URL`.

For the IAM actions that the commands need, see [[Amazon SQS IAM Policy for Shoryuken]].

## The config file

The commands build the SQS client with the options under `aws` in `config/shoryuken.yml`, when that file exists. `-C`/`--config <path>` reads them from another file. See [[aws|Shoryuken options#aws]]. A `-C` file that cannot be read prints one line and exits with status 1:

- `[FAIL] The supplied config file <path> does not exist`
- `[FAIL] The aws section of <path> must be a mapping`
- `[FAIL] Could not read the config file <path>: <error class>: <message>`, for example for invalid YAML or ERB that fails. `shoryuken sqs` does not load Rails, so ERB such as `<%= Rails.env %>` fails.

A `config/shoryuken.yml` that cannot be read only logs a warning, and the commands use the AWS SDK settings.

## ls

```shell
shoryuken sqs ls [QUEUE-NAME-PREFIX]
```

Prints a table of the queues whose names start with the prefix, or of all queues without a prefix. It shows at most 1,000 queues, the SQS limit for one `ListQueues` call. The columns are `Queue`, `Messages Available`, `Messages Inflight` and `Last Modified`.

| Option | Default | Effect |
| -------- | --------- | -------- |
| `-w`, `--watch` | | Prints the table again until you press Ctrl-C |
| `-n`, `--interval` | `2` | Seconds between two tables with `--watch` |

An unknown option is not taken as the prefix: `shoryuken sqs ls --bogus` fails with `Unknown switches "--bogus"`.

## dump

```shell
shoryuken sqs dump QUEUE-NAME
```

Receives the messages of the queue and writes them to `<queue-name>-<date>.jsonl`, one message per line. The date is today's date, for example `my-queue-2026-10-19.jsonl`.

| Option | Default | Effect |
| -------- | --------- | -------- |
| `-n`, `--number` | all | The number of messages to dump |
| `-p`, `--path` | `./` | The directory for the dump file |
| `-d`, `--delete` | `true` | Deletes the dumped messages from the queue. Use `--no-delete` to keep them |

`--number` must be at least 1, else `dump` fails with `[FAIL] Number of messages must be at least 1, got <n>`. `--path` must be an existing directory that you can write to and enter, else `dump` fails with `[FAIL] Path <path> is not a directory` or `[FAIL] Path <path> is not writable`. `dump` checks both before it receives any message.

If the dump file already exists, `dump` fails with `[FAIL] File <path> already exists`. A dump that fails or is stopped while it writes removes its file. Only a completed dump blocks the file name. So you can dump a queue only once per day into the same directory. Use another `--path` for a second dump.

Binary message attribute values are written in base64, with `"binary_value_encoding": "base64"` next to the value.

When a delete from the queue fails, `dump` prints `Could not delete <id>, code: <code>, message: <message>, sender_fault: <sender_fault>` for each message. It keeps the dump file, then fails with `[FAIL] Could not delete <n> dumped messages from <queue>` (exit status 1).

An empty queue gives `Queue <name> is empty`, and no file is written.

## requeue

```shell
shoryuken sqs requeue QUEUE-NAME PATH
```

Sends the messages of a dump file to the queue. It does not change the file.

| Option | Default | Effect |
| -------- | --------- | -------- |
| `-n`, `--batch_size` | `10` | The maximum number of messages in one send batch |

Shoryuken also keeps each batch within the SQS batch payload limit (1 MiB).

When the queue rejects a message, `requeue` prints `Could not requeue <id>, code: <code>` for it. The `Requeued <n> messages` line counts only the accepted messages. `requeue` then fails with `[FAIL] Could not requeue <n> messages from <path> to <queue>` (exit status 1).

When a whole send request fails (for example a network error, `AccessDenied` or `BatchEntryIdsNotDistinct`), `requeue` stops and fails with one line (exit status 1): `[FAIL] Could not requeue <n> messages from <path> to <queue>: <error> (<error class>). Sent the first <s> lines of <path> (<a> requeued, <r> rejected), resume from line <line>`. A re-run with the whole file sends the requeued messages again.

For a message from a FIFO queue, `requeue` sends a new `MessageDeduplicationId` only when the target queue is FIFO (its name ends with `.fifo`). It keeps the message's `MessageGroupId` for both FIFO and standard targets. Requeueing the same dump file twice delivers its messages twice: to a standard target always, to a FIFO target when the messages have a `MessageDeduplicationId`.

`requeue` decodes the base64 Binary values. It also reads dump files without `binary_value_encoding`, whose Binary values it sends as they are.

## mv

```shell
shoryuken sqs mv QUEUE-NAME-SOURCE QUEUE-NAME-TARGET
```

Receives the messages of the source queue and sends them to the target queue.

| Option | Default | Effect |
| -------- | --------- | -------- |
| `-n`, `--number` | all | The number of messages to move |
| `-d`, `--delete` | `true` | Deletes the moved messages from the source queue. Use `--no-delete` to keep them |

`--number` must be at least 1, else `mv` fails with `[FAIL] Number of messages must be at least 1, got <n>` before it receives any message. `mv` also looks up both queues before it receives any message, so a missing target queue fails without putting the source messages in flight.

When the target queue rejects a message, `mv` prints `Could not requeue <id>, code: <code>` for it and does not delete it from the source queue. The `Moved <n> messages` line counts only the accepted messages. `mv` then prints `[FAIL] Could not move <n> messages, they stay in <source>` and exits with status 1.

`mv` sends the messages in batches. With `--delete`, it deletes each accepted batch from the source queue right after the send. The messages that it does not move (rejected or not sent) are made visible again in the source queue at once. When that fails, `mv` prints `Could not release <id>, code: <code>, message: <message>` for each message, or `Could not release the messages that were not moved: <error> (<error class>)`.

When a whole send request fails (for example a network error, `AccessDenied` or `BatchEntryIdsNotDistinct`), `mv` stops sending, prints `[FAIL] Could not move <n> messages from <source> to <target>, they stay in <source>: <error> (<error class>). Moved <m> messages before the error`, and exits with status 1.

When a delete from the source queue fails, `mv` prints `Could not delete <id>, code: <code>, message: <message>, sender_fault: <sender_fault>` for each message, then `[FAIL] Could not delete <n> moved messages from <source>`, and exits with status 1.

When a whole delete request fails, `mv` stops sending, because each further batch would then be in both queues. It prints `[FAIL] Could not delete moved messages from <source>: <error> (<error class>). Stopped, <n> messages were not sent, they stay in <source>. Moved <m> messages before the error`, then `[FAIL] Could not delete <k> moved messages from <source>`, and exits with status 1.

For a message from a FIFO queue, `mv` sends a new `MessageDeduplicationId` only when the target queue is FIFO (its name ends with `.fifo`). It keeps the message's `MessageGroupId` for both FIFO and standard targets.

## Draining a queue with dump and mv

`dump` and `mv` delete the messages only after they have received all of them. Until then, the received messages are in flight. This has two effects:

- A queue with more messages than the SQS in-flight limit (about 120,000 messages, for both standard and FIFO queues) cannot be drained in one run. Run the command again for the rest. No message is lost.
- On a FIFO queue, SQS returns no more messages of a message group while the group has messages in flight. So one run takes at most one receive (up to 10 messages) per message group. Run the command again until the queue is empty.

A second `dump` of the same queue on the same day needs another `--path` (see [dump](#dump)).

## purge

```shell
shoryuken sqs purge QUEUE-NAME
```

Sends a purge request for the queue. SQS takes up to 60 seconds to delete the messages.

## create

```shell
shoryuken sqs create QUEUE-NAME
shoryuken sqs create my-queue.fifo -a ContentBasedDeduplication:true
```

| Option | Default | Effect |
| -------- | --------- | -------- |
| `-a`, `--attributes` | `{}` | Queue attributes as `Name:value` pairs |

A name that ends with `.fifo` sets `FifoQueue` to `true`. See [[FIFO Queues]].

## delete

```shell
shoryuken sqs delete QUEUE-NAME
```

Deletes the queue.
