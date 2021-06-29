## Introduction

This guide assumes Ubuntu 18.04 (Bionic) with at least 4Gb of free RAM (make sure you have enough RAM and swap [space](https://aws.amazon.com/es/premiumsupport/knowledge-center/ec2-memory-swap-file/)). If you need to update from a previous Ubuntu version, run:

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

Create a non-privileged user (ex: `dhis`):

```
$ sudo useradd -d /home/dhis -m dhis
$ sudo -u dhis mkdir /home/dhis/config
```

Install dependencies:

```
$ sudo apt-get install postgresql-10 postgresql-contrib-10 postgresql-10-postgis-2.4 tomcat8-user
```

Set up the database:

```
$ sudo -u postgres createuser -SDRP dhis
$ sudo -u postgres createdb -O dhis dhis2
$ sudo -u postgres psql -c "create extension postgis;" dhis2
$ sudo vi /etc/postgresql/10/main/postgresql.conf # Set max_locks_per_transaction = 1024
$ sudo systemctl restart postgresql
```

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
# Database schema behavior, can be validate, update, create, create-drop
connection.schema = update
```

Create and setup Tomcat instance:

```
$ sudo su dhis
$ tomcat8-instance-create tomcat-dhis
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
$ wget https://releases.dhis2.org/2.32/2.32.4/dhis.war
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

## Start/stop the instance manually

```
$ sudo /etc/init.d/tomcat start 
$ sudo /etc/init.d/tomcat stop
$ sudo /etc/init.d/tomcat restart
```

### Settings

`System settings -> Server -> Number of database server CPUs`: [half of # of cpus]

To check the number of CPUs: `$ cat /proc/cpuinfo  | grep processor`

### Logs

```
$ sudo tail -f /home/dhis/tomcat-dhis/logs/catalina.out
```

