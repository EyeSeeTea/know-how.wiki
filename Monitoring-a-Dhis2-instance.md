## Install

```
$ sudo apt update && sudo apt install monit
$ sudo systemctl start monit
```

## Setup

Setup a pidfile for tomcat/catalina (`path/to/tomcat/bin/setenv.sh`). An example:

```
export CATALINA_PID=/home/dhis/config/tomcat.pid
```

Add an entry to monitor the Tomcat instance (`/etc/monit/conf.d/dhis2.conf`):

```
check process tomcat with pidfile "/home/dhis/config/tomcat.pid"
  start program = "/home/dhis/tomcat-dhis/bin/startup.sh" as uid tomcat gid tomcat
  stop program = "/home/dhis/tomcat-dhis/bin/shutdown.sh" as uid tomcat gid tomcat
  if failed port 8080 then alert
  if failed port 8080 for 5 cycles then restart
```

Enable the HTTP server (`/etc/monit/monitrc`):

```
set httpd port 2812 and
      allow admin:PASSWORD
```

Check the configuration file syntax and restart:

```
$ sudo monit -t
$ sudo systemctl restart monit
$ sudo monit status
```

## Monitor state

```
$ sudo monit summary
```

