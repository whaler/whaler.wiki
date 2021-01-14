Whaler is a tool for defining and running multi-container [Docker](https://www.docker.com/) applications. With Whaler, you use a Whaler file to configure your application’s services. Then, using a single command, you create and start all the services from your configuration.

* Define the services that make up your app in `whaler.yml` so they can be run together in an isolated environment.

```yml
services:
    node:
        build:
            - ./app.js: |
                const http = require('http');
                const server = http.createServer((req, res) => {
                    res.statusCode = 200;
                    res.setHeader('Content-Type', 'text/html');
                    res.end('Hello, world!');
                });
                server.listen(5000, '0.0.0.0', () => {
                    console.log(`Server started`);
                });
            - Dockerfile: |
                FROM node:14.15
                ADD ./app.js /usr/src/app/index.js
        workdir: /usr/src/app
        entrypoint: node
        cmd: index.js
    nginx:
        ports:
            - 5000:5000
        build:
            - ./nginx.conf: |
                events {
                    worker_connections 1024;
                }
                http {
                    upstream node {
                        server node:5000;
                    }
                    server {
                        listen 5000;

                        location / {
                            proxy_pass http://node;
                        }
                    }
                }
                daemon off;
            - Dockerfile: |
                FROM nginx:1.18
                ADD ./nginx.conf /etc/nginx/nginx.conf
        cmd: nginx
```

* Lastly, run `whaler start --init` and Whaler will init and start your entire app.

For more information about the Whaler file, see the [[Whaler file reference]]