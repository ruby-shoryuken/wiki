## Heroku

Add `worker` in your [Procfile](https://devcenter.heroku.com/articles/procfile):

```shell
worker: bundle exec shoryuken ...
```

Then:

```shell
heroku ps:scale worker=1
```

Shoryuken does not require a `web` process, so you can disable `web`, in case you do not need it.

```shell
heroku ps:scale web=0
```

## Capistrano

Use [capistrano-shoryuken](https://github.com/joekhoobyar/capistrano-shoryuken).

## OpsWorks

See [OpsWorks Recipe](https://github.com/carpet/opsworks-shoryuken).

## AWS Elastic Beanstalk

See [[AWS Beanstalk Config]].

## systemd integration

See [systemd integration](https://github.com/ruby-shoryuken/shoryuken/issues/320#issuecomment-282290069).

A minimal unit file:

```ini
# /etc/systemd/system/shoryuken.service
[Unit]
Description=Shoryuken
After=network.target

[Service]
Type=simple
WorkingDirectory=/var/www/myapp/current
Environment=RAILS_ENV=production
ExecStart=/usr/local/bin/bundle exec shoryuken -R -C config/shoryuken.yml
# systemd stops with SIGTERM: Shoryuken waits up to `timeout` seconds for busy workers
TimeoutStopSec=30
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Keep `TimeoutStopSec` more than 1 second above Shoryuken's `timeout` (see [Shutdown](#shutdown)). Do not map `ExecReload` to USR1: USR1 makes Shoryuken exit (see [[Signals]]). When SQS still fails after the fetch retries (a fatal dispatch error, see [[Health Checks]]), Shoryuken exits with status 1, so `Restart=on-failure` restarts it. How long the fetch retries take depends on the AWS SDK retry mode (see [[Retries of the AWS SDK|Configure the AWS Client#retries-of-the-aws-sdk]]). After a USR1, TERM or INT that you send, Shoryuken exits with status 0.

## Shutdown

Set `timeout` below the time your platform waits before it kills the process, with more than 1 second to spare: when a worker killed after `timeout` still runs, Shoryuken waits up to 1 second for it. If you send `USR1` before the platform kills the process, with [[Long Polling]] that graceful stop can also take up to the long poll wait (`wait_time_seconds`, or the queue's `ReceiveMessageWaitTimeSeconds` when Shoryuken sends none) before the `timeout` window starts. A `TERM` or `INT` sent during that graceful stop still kills busy workers after `timeout`, without waiting for the long poll. See [[Signals]].

| Platform | Window | Setting |
| -------- | ------ | ------- |
| Heroku | 30 s | none (fixed) |
| Kubernetes | 30 s | `terminationGracePeriodSeconds` |
| Amazon ECS | 30 s | `stopTimeout` |
| Render | 30 s | `maxShutdownDelaySeconds` |
| `docker stop` | 10 s | `-t` / `--timeout` |
| Fly.io | 5 s | `kill_timeout` |

Sources: [Heroku](https://devcenter.heroku.com/articles/dyno-shutdown-behavior), [Kubernetes](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/), [Amazon ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definition_parameters.html), [Render](https://render.com/docs/deploys), [Docker](https://docs.docker.com/reference/cli/docker/container/stop), [Fly.io](https://fly.io/docs/reference/configuration/).

The default `timeout` of 25 s is above the window of both `docker stop` (10 s) and Fly.io (5 s), so set `timeout` lower there (for example 8 for `docker stop` and 3 for Fly.io) or raise the platform window (`-t` of `docker stop`, `kill_timeout` on Fly.io).
