# Environments

Define config environments

```yml
x:
    foo: bar
    ~dev,test:
        foo: baz
y:
    foo: bar
~prod:
    y:
        foo: baz
    z:
        foo: qux
~test:
    w:
        baz: foo
```

For app in `dev` mode, config will look like:

```yml
x:
    foo: baz
y:
    foo: bar
```

For app in `prod` mode, config will look like:

```yml
x:
    foo: bar
y:
    foo: baz
z:
    foo: qux
```

For app in `test` mode, config will look like:

```yml
x:
    foo: baz
y:
    foo: bar
w:
    baz: foo
```

For app in `prod,test` mode, config will look like:

```yml
x:
    foo: baz
y:
    foo: baz
z:
    foo: qux
w:
    baz: foo
```

# Services

Define a set of `services` using `whaler.yml`

```yml
services:
    service-name:
        # service configurations
    ...
```

## Service configurations

### image

Specify the `image` to start the container from. If the `image` does not exist, Whaler attempts to pull it. If you specify `image` together with `build` or `dockerfile`, then Whaler tags the built image with the tag specified in `image`.

```yml
image: redis
image: ubuntu:16.04
image: cravler/rsync
```

### dockerfile

Specify the `dockerfile` for built image. `build` can be specified as a string containing a path to the build context.

```yml
build: ./dir # optional
dockerfile: |
    FROM ubuntu:16.04
```

### build

`build` can be specified as a string containing a path to the build context.

```yml
image: some_name # optional
build: ./dir
```

or an array containing build context.

```yml
build:
    - ./dir
    - Dockerfile: |
        FROM ubuntu:16.04
```

or an object with:

#### context

You can use either a string or an array.

```yml
build:
    context: ./dir

build:
    context:
        - ./dir
        - ./file.txt # overwrite already defined file.txt
        - ./run.sh:
            mode: 775
            content: |
                #!/bin/sh
                cd ..
                pwd
```

#### dockerfile

Alternate Dockerfile. Whaler uses an alternate file to build with. A build path must also be specified.

```yml
build:
    context: ./dir
    dockerfile: Dockerfile-alternate
```

#### args

Add build arguments, which are environment variables accessible only during the build process. See documentation [here](https://docs.docker.com/engine/reference/builder/#arg).

```yml
build:
    args:
        ENV: development
        SESSION_SECRET: XXX

build:
    args:
        - ENV=development
        - SESSION_SECRET=XXX
```
#### target

Build the specified stage as defined inside the `Dockerfile`. See the [multi-stage build docs](https://docs.docker.com/develop/develop-images/multistage-build/) for details.

```yml
build:
    target: production
```

#### pull

Attempt to pull the image even if an older image exists locally.

```yml
build:
    pull: false # default: true
```

### restart

The behavior to apply when the container exits. The default is not to restart.

```yml
restart: always # Always restart
restart: unless-stopped # Restart always except when the user has manually stopped the container
restart:
    name: on-failure # Restart only when the container exit code is non-zero
    max_retry: 0 # If `on-failure` is used, the number of times to retry before giving up
```

### logging

Logging configuration for the service. See documentation [here](https://docs.docker.com/engine/admin/logging/overview/).

```yml
logging:
    driver: json-file
    options:
        max-size: '1m'
        max-file: '3'
```

### labels

Add metadata to containers using [Docker labels](https://docs.docker.com/engine/userguide/labels-custom-metadata/).

```yml
labels:
    com.example.name: Name
    com.example.version: 1.0.0
    com.example.description: Description
    com.example.empty-value: ""
    com.example.config:
        foo: bar
        baz:
            - x: 1
              y: 2
            - x: 3
              y: 4
        qux:
            - ONE
            - TWO
```

### env

Add environment variables. You can use either an array or a dictionary.

```yml
env:
    - ENV=development
    - SHOW=true
    - SESSION_SECRET

env:
    ENV: development
    SHOW: 'true'
    SESSION_SECRET:
```

### extra_hosts

Add hostname mappings. Use the same values as the docker client --add-host parameter.

```yml
extra_hosts:
    - "google:8.8.8.8"
    - "mysql:container:mysql" # use container ip
```

### volumes_from

Mount all of the volumes from another service or container, optionally specifying read-only access `ro` or read-write `rw`. If no access level is specified, then read-write will be used.

```yml
volumes_from:
    - service_name
    - service_name:ro
    - container:container_name
    - container:container_name:rw
```

### volumes

You can use either an array or a dictionary.

```yml
volumes:
    - /var/lib/mysql # Just specify a path and let the Engine create a volume
    - /opt/data:/var/lib/mysql # Specify an absolute path mapping
    - ./cache:/tmp/cache # Path on the host, relative to the Whaler file

volumes:
    /var/lib/mysql:
    /opt/data: /var/lib/mysql
    ./cache: /tmp/cache
```

### ports

Expose ports. Specify both ports `HOST:CONTAINER`.

```yml
ports:
    - 3000:3000
    - 5000:5000/tcp
    - 7000:7000/udp
    - 0.0.0.0:8000:8000
```

### entrypoint

Override the default `ENTRYPOINT`.

```yml
entrypoint: /usr/src/entrypoint.sh

entrypoint: |
    #!/bin/sh
    echo $@
```

### workdir

Override the default `WORKDIR`.

```yml
workdir: /usr/src/app
```

### cmd

Override the default `CMD`.

```yml
cmd: ./cmd.sh

cmd: |
    #!/bin/sh
    cd ..
    pwd
```

### wait

Specify timeout while print service logs.

```yml
wait: 10s

wait: 10m
cmd: |
    #!/bin/sh
    @whaler wait 3s # wait 3 sec instead of 10 min and go to next service
```

### extend

Extend another service, in the current file, optionally overriding configuration. Ignoring keys: `ports`, `scale`

```yml
extend: service-name

# extend only selected
extend:
    service: servive-name
    type: include
    keys:
        - env
        - volumes
# short alternative
extend: servive-name&env,volumes

# extend all except selected
extend:
    service: servive-name
    type: exclude
    keys:
        - env
        - volumes
# short alternative
extend: servive-name!env,volumes

# experimental
extend:
    service: service-name
    fn: !!js/function >
        function (_) {
            return Object.assign({}, _.service, _.local);
        }
```

### extends

Enables sharing of common configurations among different files. Extending services is useful if you have several services that reuse a common set of configuration options. Using extends you can define a common set of service options in one place and refer to it from anywhere.

```yml
extends:
    file: common-services.yml
    service: servive-name
```

This instructs Whaler to re-use the configuration for the `servive-name` service defined in the `common-services.yml` file. Suppose that` common-services.yml` looks like this:

```yml
services:
    servive-name:
        ...
```

### scale `experimental`

Scale service configuraion.

```yml
scale: 5
```

# Volumes

Define a set of `volumes` using `whaler.yml`

```yml
volumes:
    volume-name:
        # volume configurations
    ...
```

## Volume configurations

An entry under the top-level `volumes` key can be empty, in which case it uses the default driver configured by the Engine (in most cases, this is the `local` driver). Optionally, you can configure it with the following keys:

### external

If set to `true`, specifies that this volume has been created outside of Whaler. Whaler does not attempt to create it, and raises an error if it doesn’t exist.

`external` cannot be used in conjunction with other volume configuration keys (`driver`, `driver_opts`, `labels`).

In the example below, instead of attempting to create a volume called `whaler_vlm.<app_name>.data`, Whaler looks for an existing volume simply called `data` and mount it into the db service’s containers.

```yml
services:
    db:
        image: postgres
        volumes:
            data: /var/lib/postgresql/data

volumes:
    data:
        external: true
```

You can also specify the name of the volume separately from the name used to refer to it within the Whaler file:

```yml
external:
    name: actual-name-of-volume
```

### driver

Specify which volume driver should be used for this volume. Defaults to whatever driver the Docker Engine has been configured to use, which in most cases is `local`. If the driver is not available, the Engine returns an error when Whaler tries to create the volume.

```yml
driver: local
```

### driver_opts

Specify a list of options as key-value pairs to pass to the driver for this volume. Those options are driver-dependent - consult the driver’s documentation for more information.

```yml
# binding volume
driver_opts:
    o: bind
    type: none
    device: ${APP_PATH}
```

### labels

Add metadata to containers using [Docker labels](https://docs.docker.com/config/labels-custom-metadata/).

```yml
labels:
    com.example.name: Name
    com.example.version: 1.0.0
    com.example.description: Description
    com.example.empty-value: ""
    com.example.config:
        foo: bar
        baz:
            - x: 1
              y: 2
            - x: 3
              y: 4
        qux:
            - ONE
            - TWO
```
