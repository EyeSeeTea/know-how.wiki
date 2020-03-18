## Install

```
$ sudo apt update && sudo apt install monit
$ sudo systemctl start monit
```

## Setup

Main configuration is found at `/etc/monit/monitrc`. Let's enable the HTTP server (`http://IP:2812`) and set a daemon cycle.

```
set httpd port 2812 and
      allow admin:PASSWORD
...
set daemon 300 # time cycle (seconds)
```

Setup a pidfile for tomcat (`path/to/tomcat/bin/setenv.sh`). An example:

```
export CATALINA_PID=/home/dhis/config/tomcat.pid
```

Add an entry to monitor the Tomcat instance (`/etc/monit/conf.d/dhis2.conf`):

```
check host tomcat-PRO with address localhost
  start program = "/home/dhis/tomcat-dhis/bin/startup.sh" as uid dhis gid dhis
  stop program = "/home/dhis/tomcat-dhis/bin/shutdown.sh" as uid dhis gid dhis
  if failed
    port 8080
    protocol http
    request "/dhis-web-commons/security/login.action"
    status = 200
  then restart
```

Finally, check the configuration file syntax and restart:

```
$ sudo monit -t
$ sudo systemctl restart monit
$ sudo monit status
```

## Monitor state

```
$ sudo monit summary
```