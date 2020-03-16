## Install

```
$ sudo apt update && sudo apt install monit
$ sudo systemctl start monit
```

## Setup

Enable the HTTP server:

```
set httpd port 2812 and
      allow admin:PASSWORD
```