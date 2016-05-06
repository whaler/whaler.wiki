As an authentication method, Whaler uses SSL. For both client and server you will need to create and sign certificates.

## Remote machine.

Generate CA keys

```sh
openssl genrsa -out ca.key 2048
openssl req -x509 -new -nodes -key ca.key -days 10000 -out ca.crt -subj "/O=Whaler CA/CN=ca"
```

Generate server keys

```sh
openssl genrsa -out server.key 2048
openssl req -new -key server.key -out server.csr -subj "/O=Whaler Server/CN=localhost"
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out server.crt -days 10000
rm *.csr
```

Generate client keys

```sh
openssl genrsa -out whaler.key 2048
openssl req -new -key whaler.key -out whaler.csr -subj "/O=John Doe/CN=john.doe"
openssl x509 -req -in whaler.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out whaler.crt -days 365
rm *.csr
```

Put three files into `/etc/whaler/ssl`:

* ca.crt
* server.crt
* server.key

```sh
sudo mkdir -p /etc/whaler/ssl
sudo mv server.* /etc/whaler/ssl/
sudo cp ca.crt /etc/whaler/ssl/
sudo chmod go-rwx -R /etc/whaler/ssl
```

Start daemon

```sh
whaler daemon
```

## Local machine

Copy client keys into `~/.whaler/ssl`:

* whaler.crt
* whaler.key

Rename your `whaler.*` files so the file names would contain domain name or IP of the remote machine you will use the keys to connect to.

Test connection to server

```sh
whaler -H <domain name or IP>
```