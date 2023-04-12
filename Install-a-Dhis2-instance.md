## Introduction

Target: DHIS2 2.32. 

Target OS:  Ubuntu 18.04 or 20.04 

## Update Ubuntu

If you need to update from a previous Ubuntu version, run:

```
$ sudo apt install update-manager-core
$ sudo do-release-upgrade
```

Check also the [official guide](https://docs.dhis2.org/en/manage/performing-system-administration/dhis-core-version-236/installation.htm).

## Setup

Set the timezone:

```
$ sudo dpkg-reconfigure tzdata
```

Create a non-privileged user `dhis`:

```
$ sudo useradd -d /home/dhis -m dhis
$ sudo -u dhis mkdir /home/dhis/config
```

Install dependencies:

```
$ sudo apt install openjdk-8-jdk

# Ubuntu 18.04
$ sudo apt-get install postgresql-10 postgresql-contrib-10 postgresql-10-postgis-2.4 tomcat8-user
# Ubuntu 20.04
$ sudo apt-get install postgresql postgresql-contrib postgresql-12-postgis-3 tomcat9-user
```

Configure custom postgres parameters:

```
# /etc/postgresql/VERSION/main/postgresql.conf 

checkpoint_completion_target = 0.8
effective_cache_size = 8000MB
maintenance_work_mem = 1024MB
max_connections = 1000
max_locks_per_transaction = 200
random_page_cost = 1.1
shared_buffers = 3200MB
synchronous_commit = off
temp_buffers = 16MB
track_activity_query_size = 8192
wal_writer_delay = 10000ms
work_mem = 24MB
```

Set up the database:

```
$ sudo -u postgres createuser -SDRP dhis
$ sudo -u postgres createdb -O dhis dhis2
$ sudo -u postgres psql -c "create extension postgis;" dhis2
$ sudo systemctl restart postgresql
```

To open the Postgres server to external network connections, follow [this](https://stackoverflow.com/a/47845784/188031).

Configure Dhis2 main configuration file:

```
$ sudo -u dhis vi /home/dhis/config/dhis.conf
```

```
connection.dialect = org.hibernate.dialect.PostgreSQLDialect
connection.driver_class = org.postgresql.Driver
connection.url = jdbc:postgresql:dhis2
connection.username = dhis
connection.password = PASSWORD
connection.schema = update
```

Create and set up a Tomcat instance folder:

```
$ sudo su dhis
# Ubuntu 18.04
$ tomcat8-instance-create tomcat-dhis
# Ubuntu 20.04
$ tomcat9-instance-create tomcat-dhis
$ vi ~/tomcat-dhis/bin/setenv.sh
```

At the bottom of the file, add:

```
export JAVA_HOME='/usr/lib/jvm/java-8-openjdk-amd64/'
export JAVA_OPTS='-Xmx7500m -Xms4000m'
export DHIS2_HOME='/home/dhis/config'
```

Open `~/tomcat-dhis/conf/server.xml` and make sure the `Connector` tag has the `relaxedQueryChars` attribute:

```
<Connector port="8080"
  ....
  relaxedQueryChars='\ { } | [ ]'
/>
```

Download the WAR to deploy:

```
$ wget https://releases.dhis2.org/2.32/2.32.6/dhis.war
$ mv dhis.war ~/tomcat-dhis/webapps/ROOT.war
```

Create a boot-up script:

```
$ sudo vi /etc/init.d/tomcat
```

```
#!/bin/sh
#Tomcat init script

HOME=/home/dhis/tomcat-dhis/bin

case $1 in
start)
   sudo -u dhis ${HOME}/startup.sh
   ;;
stop)
   sudo -u dhis ${HOME}/shutdown.sh
   ;;
restart)
   sudo -u dhis ${HOME}/shutdown.sh
   sleep 5
   sudo -u dhis ${HOME}/startup.sh
   ;;
esac
exit 0
```

```
$ sudo chmod +x /etc/init.d/tomcat
$ sudo update-rc.d -f tomcat defaults 81
```

## Using port below 1024

A non-root user like `dhis2` cannot open a port below 1024. To avoid running the process as root, we can add a capability to the executable. For example:

```
$ sudo setcap cap_net_bind_service=ep /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/java
```

## Start/stop the instance manually

```
$ sudo /etc/init.d/tomcat (start | stop | restart)
```

### Settings

`System settings -> Server -> Number of database server CPUs`: [half of # of cpus]

To check the number of CPUs: `$ cat /proc/cpuinfo | grep processor`

### Logs

```
$ sudo tail -f /home/dhis/tomcat-dhis/logs/catalina.out
```