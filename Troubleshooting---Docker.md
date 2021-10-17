# Some possible errors and how to fix




### 1) 

**Error:**

If you start the container and these error are happening:

```
gamou_db    | /usr/local/bin/docker-entrypoint.sh: running /docker-entrypoint-initdb.d/script.sh
gamou_db    | Error:
gamou_db    |     Environment variable 'DB_USER' not set.
gamou_db    |     Make sure you have the following environment variables set:
gamou_db    |       DB_USER DB_PASSWORD DB_DATABASE POSTGRES_USER
gamou_db    | Aborting.
gamou_db exited with code 1
```
To solve:

Set down all containers and up its using `docker-compose up`

Before that run the commmands:

```
docker exec -it gamou_app rails db:create

docker exec -it gamou_app rails db:migrate
```


