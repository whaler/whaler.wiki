## Install Consul

For more info [see](https://learn.hashicorp.com/tutorials/consul/get-started)

### Method 1: [Docker machine](https://docs.docker.com/machine)

```sh
docker-machine create -d virtualbox whaler-network
eval "$(docker-machine env whaler-network)"
docker run -d --restart always \
    -e 'CONSUL_LOCAL_CONFIG={"disable_update_check": true}' \
    -p 8500:8500 \
    -h consul \
    --name consul \
    consul agent -server -bootstrap-expect=1 -client=0.0.0.0
docker-machine ip whaler-network
```

### Method 2: [Install locally](https://learn.hashicorp.com/tutorials/consul/get-started-install)

#### Configure systemd (Auto start)

/etc/systemd/system/consul.service

```ini
[Unit]
Description=Consul Server
After=network.target

[Service]
User=consul
Group=consul
ExecStart=/usr/bin/consul agent -data-dir=/consul/data -server -bootstrap-expect=1 -advertise=127.0.0.1 -client=127.0.0.1
ExecReload=/bin/kill -9 $MAINPID
KillSignal=SIGINT
Restart=on-failure
RestartSec=1

[Install]
WantedBy=multi-user.target
```

```sh
sudo addgroup consul
sudo adduser --disabled-login --home /consul --ingroup consul consul
sudo systemctl enable consul
sudo service consul start
```

#### Manual start

```sh
mkdir -p ~/consul/data
consul agent \
    -data-dir=$(realpath ~/consul/data) \
    -server \
    -bootstrap-expect=1 \
    -advertise=127.0.0.1 \
    -client=127.0.0.1
```

## Edit config files

/etc/default/docker

```sh
DOCKER_OPTS="--cluster-store consul://<IP>:8500"
```

/lib/systemd/system/docker.service

```ini
EnvironmentFile=-/etc/default/docker
ExecStart=/usr/bin/dockerd $DOCKER_OPTS -H fd://
```

## Create whaler config file

/etc/whaler/config.json

```json
{
    "network": {
        "driver": "overlay"
    }
}
```
