## Introduction

This guide assumes Ubuntu 18.04 (Bionic) with at least 4Gb of free RAM. If you need to update from a previous Ubuntu version, run:

```
$ sudo apt install update-manager-core
$ sudo do-release-upgrade
```

## Setup

Set the timezone:

```
$ sudo dpkg-reconfigure tzdata
```

Create a non-privileged user (ex: `dhis`):

```
$ sudo useradd -d /home/dhis -m dhis -s /bin/false
$ sudo -u dhis mkdir /home/dhis/config
```

Install dependencies:

```
$ sudo apt-get install postgresql-10 postgresql-contrib-10 postgresql-10-postgis-2.4 tomcat8-user
```

Configure Postgres:

```
$ sudo -u postgres createuser -SDRP dhis
$ sudo -u postgres createdb -O dhis dhis2
$ sudo -u postgres psql -c "create extension postgis;" dhis2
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