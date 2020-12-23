First, enable HTTPS with Let's Encypt -> https://certbot.eff.org/lets-encrypt/ubuntubionic-other

```
 - Congratulations! Your certificate and chain have been saved at:
   /etc/letsencrypt/live/dev.eyeseetea.com/fullchain.pem
   Your key file has been saved at:
   /etc/letsencrypt/live/dev.eyeseetea.com/privkey.pem
   Your cert will expire on 2021-03-23. To obtain a new or tweaked
   version of this certificate in the future, simply run certbot
   again. To non-interactively renew *all* of your certificates, run
   "certbot renew"
```

Configure nginx to support HTTPS using the certificates created by certbot:

https://gist.github.com/nrollr/9a39bb636a820fb97eec2ed85e473d38

Config nginx to proxy http://dev.eyeseetea.com/INSTANCE to its port:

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