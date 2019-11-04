## Machines

Host: dev2.eyeseetea.com

## DHIS2 instances 

We use [d2-docker](https://github.com/eyeseetea/d2-docker)

### Setup

```
$ d2-docker create core tokland/dhis2-core:2.30 --version=2.30
$ d2-docker create data tokland/dhis2-data:2.30-msf --sql=msf-db.sql.gz
```

### Typical usage

```
$ d2-docker list
```

```
$ d2-docker start eyeseetea/dhis2-data:2.30-msf --port 8082 --detach --keep-containers
```

```
$ d2-docker stop eyeseetea/dhis2-data:2.30-msf
```