Update the Postgres configuration file:

```
# /var/lib/postgresql/data/postgresql.conf

logging_collector = on
log_directory = 'pg_log'
log_statement = 'all'
log_filename = 'postgresql-%Y-%m-%d.log'
log_rotation_age = 1d
```

Restart docker and then analyze the output:

```
docker exec -it d2-docker-docker-eyeseetea-com-samaritans-2-36-10-1-sp-cpr-test-db-1 \
  tail -f /var/lib/postgresql/data/pg_log/postgresql-2023-06-14.log
```