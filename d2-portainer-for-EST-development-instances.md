## Add a new instance

Login into `dev.eyeseetea.com`, edit `/etc/nginx/sites-available/secure`, add an entry and restart (`systemctl reload nginx`): 

```
location /msf/ { proxy_pass http://localhost:8088/msf/; }
```

Update the d2-portainer configuration file:

https://raw.githubusercontent.com/tokland/d2-portainer-config/master/config.json

## Setup

Enable HTTPS with Let's Encrypt: https://certbot.eff.org/lets-encrypt/ubuntubionic-other

Configure nginx to support HTTPS using the certificates created by certbot: https://gist.github.com/nrollr/9a39bb636a820fb97eec2ed85e473d38

Config nginx to proxy instances `https://dev.eyeseetea.com/NAME` to each local port:

```
server {
    ....
    proxy_set_header Host $host;

    location /samaritans/ { proxy_pass http://localhost:8087/samaritans/; }
}
```

Example to start an instance with d2-docker at `https://dev.eyeseetea.com/samaritans` -> `http://localhost:8087/samaritans`.

```
$ d2-docker start eyeseetea/dhis2-data:2.32-samaritans --port=8087 --deploy-path=samaritans --tomcat-server-xml server-https.xml
```

Where `server-https.xml` it's an standard Tomcat `server.xml` with attribute `scheme="https"` for Catalina connector 8080.

Now install d2-portainer with a custom `config.ts` that match the configuration of instances in nginx: https://github.com/EyeSeeTea/d2-portainer