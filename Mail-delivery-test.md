You have already a local dhis2 instance up and running and you want to test some email notifications but you don't have access to a proper mail server or you cannot perform such tests from your machine.

If you are using tomcat directly, just take note of your IP address (or use localhost)

If you are running d2-docker, extract its gateway from your running core container:

```
for container in $(docker ps | awk '/d2-docker.*core.1$/ {print $NF}') ; do 
    echo -n "$container : "
    docker inspect -f '{{range .NetworkSettings.Networks}}{{.Gateway}}{{end}}' $container
done
```

Run this docker for the test SMTP server:

```
docker run -d --rm \
  --name mailpit \
  -p 8025:8025 \
  -p 587:1025 \
  -e MP_MAX_MESSAGES=5000 \
  -e MP_SMTP_AUTH_ACCEPT_ANY=1 \
  -e MP_SMTP_AUTH_ALLOW_INSECURE=1 \
  axllent/mailpit
```

If you want to keep the messages between restarts, just add a volume and store the database there:

```
  -v $(pwd)/data:/data \
  -e MP_DATABASE=/data/mailpit.db \
```

Configure your [local DHIS2 mail settings](http://localhost:8080/dhis-web-settings/index.html#/email) to use this server (assuming default 8080 port):

```
Host name: 172.16.0.1 # Adjust here to the IP address you annotated before
Port: 587
user / pass: test / test
TLS: no
```

Check the inbox at http://localhost:8025