Whaler is a tool for defining and running multi-container [Docker](https://www.docker.com/) applications. With Whaler, you use a Whaler file to configure your application’s services. Then, using a single command, you create and start all the services from your configuration.

* Define the services that make up your [app](https://raw.githubusercontent.com/whaler/whaler/master/examples/hello-world/app.py) in `whaler.yml` so they can be run together in an isolated environment.

```yml
services:
    redis:
        image: redis:3
    flask:
        dockerfile: |
            FROM python:2.7.8
            RUN pip install Flask redis
        workdir: /usr/src/app
        volumes:
            - .:/usr/src/app
        ports:
            - 5000:5000
        entrypoint: python
        cmd: app.py
```

* Lastly, run `whaler start --init` and Whaler will init and start your entire app.

For more information about the Whaler file, see the [Whaler file reference](Whaler file reference)