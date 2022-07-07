```
export MOODLE_URL="https://moodle.acme.com"
export MOODLE_SSLPROXY=true
export MOODLE_REVERSE_PROXY="false"
...
```

And run:

```
docker-compose up -d
```

## Testing & Production

- Build the image

```
docker build -t moodle .
```

- Provision a mysql database and import the database: **database/dump.sql**
- Provision a redis database
- Run with your own variables

Example:

```
docker run -it -p 80:80 \
-e MYSQL_HOST=10.10.10.1  \
-e MYSQL_PORT=3306  \
-e MYSQL_DB=moodle  \
-e MYSQL_USER=moodle  \
-e MYSQL_USER_PASSWORD=testpass  \
-e REDIS_HOST=10.10.10.2  \
-e REDIS_PORT=6379  \
-e REDIS_PASSWORD=yourpassword  \
-e MOODLE_URL=https://moodle.acme.com  \
-e MOODLE_SSLPROXY=true  \
-e MOODLE_REVERSE_PROXY=false  \
-e TZ=America/Lima  \
--name moodle moodle
```

If you have some variables platform like configurator, you don't need to pass all the variables:

```
docker run -d --name moodle -it --rm -p 80:80 \
-e CONFIGURATOR_GET_VARIABLES_FULL_URL=http://10.10.10.3:2708/api/v1/variables?application=moodle \
-e CONFIGURATOR_AUTH_HEADER=apiKey:changeme \
-e TZ=America/Lima  \
--name moodle moodle
```