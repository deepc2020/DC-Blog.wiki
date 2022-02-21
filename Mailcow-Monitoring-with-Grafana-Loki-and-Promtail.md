To send all Docker Container Logs to Loki, different ways are available
The first and obviouse is to use [Loki Plugin for Docker](https://hub.docker.com/r/grafana/loki-docker-driver). But you have to change the default logging driver.
This is unfortunatly not always possible. For exampel Mailcow depends on Logs in the default way (JSON).

But as Grafana Documentation discribes under Known issues[^2], there is a way to use Promtail with the JSON Driver.
Thanks to @tuxuser you can extend the logs, so that you can work with tags in Loki.[^1]

The following is the documentation what i did for my [Mailcow](https://mailcow.email/)instance to work with my logs.



[^1]: [tuxuser](https://gist.github.com/ruanbekker/c6fa9bc6882e6f324b4319c5e3622460?permalink_comment_id=3607388#gistcomment-3607388).
[^2]: [Grafana Documentation for Loki Plugin](https://grafana.com/docs/loki/latest/clients/docker-driver/).