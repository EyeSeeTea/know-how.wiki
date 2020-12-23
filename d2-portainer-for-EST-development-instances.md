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

Configure nginx to support HTTPS (https://gist.github.com/nrollr/9a39bb636a820fb97eec2ed85e473d38).

Config nginx to proxy http://dev.eyeseetea.com/INSTANCE to its port.