To send all Docker Container Logs to Loki, different ways are available.
The first and obviouse is to use [Loki Plugin for Docker](https://hub.docker.com/r/grafana/loki-docker-driver). But you have to change the default logging driver.
This is unfortunatly not always possible. For exampel Mailcow depends on Logs in the default way (JSON).

But as Grafana Documentation discribes under [known issues](https://grafana.com/docs/loki/latest/clients/docker-driver/) , there is a way to use Promtail with the JSON Driver. \
Thanks to [tuxuser](https://gist.github.com/ruanbekker/c6fa9bc6882e6f324b4319c5e3622460?permalink_comment_id=3607388#gistcomment-3607388) you can extend the logs, so that you can work with tags in Loki. [^1]

The following is the documentation what i did for my [Mailcow](https://mailcow.email/) instance to work with my logs.

# Change Docker Daemon Defaults
As the default json driver only sends the log context to file, the only accessable label in Loki is the filename, that contains of unreadable docker pathes. To get Docker to extend the log Information with Tags like the Container Name you have to extend the `/etc/docker/daemon.json` with the following content. ([Patchfile](https://github.com/deepc2020/DC-Blog/blob/main/monitoring/docker/PatchDaemon))

```
"log-driver": "json-file","log-opts": {"tag": "{{.ImageName}}|{{.Name}}|{{.ImageFullID}}|{{.FullID}}"}
```

:warning:  `This change affacts only new containers. Existing containers need to be rebuild (e.g. Update Mailcow)`


# Promtail Container

```YAML
version: '3.3'
services:
    promtail:
        container_name: promtail
        volumes:
            - '/opt/docker/promtail:/etc/promtail'
            - '/var/log:/opt/var/log:ro'
            - '/var/lib/docker/containers:/opt/var/lib/docker/containers:ro'
        image: 'grafana/promtail:main'
        restart: always

```

# Promtail Config
At last you have to config your promtail container to send the logs and to convert the tags for loki. ([Config File](https://github.com/deepc2020/DC-Blog/blob/main/monitoring/docker/config.yml))

```
server:
  http_listen_port: 0
  grpc_listen_port: 0

positions:
  filename: /tmp/positions.yaml

client:
  url: https://...

# Docker JSON Logs
- job_name: containers
  static_configs:
  - targets:
      - localhost
    labels:
      job: containerlogs
      __path__: /opt/var/lib/docker/containers/*/*log

  pipeline_stages:
  - json:
      expressions:
        output: log
        stream: stream
        attrs:
  - json:
      expressions:
        tag:
      source: attrs
  - regex:
      expression: (?P<image_name>(?:[^|]*[^|])).(?P<container_name>(?:[^|]*[^|])).(?P<image_id>(?:[^|]*[^|])).(?P<container_id>(?:[^|]*[^|]))
      source: tag
  - timestamp:
      format: RFC3339Nano
      source: time
  - labels:
      tag:
      stream:
      image_name:
      container_name:
      image_id:
      container_id:
  - output:
      source: output
```


[^1]: https://gist.github.com/ruanbekker/c6fa9bc6882e6f324b4319c5e3622460?permalink_comment_id=3607388#gistcomment-3607388
