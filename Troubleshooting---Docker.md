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

---

### 2) 

**Error:**

If you start the container and these error are happening:

```
Recreating gamou_db ... 

ERROR: for gamou_db  "host" network_mode is incompatible with port_bindings

ERROR: for database  "host" network_mode is incompatible with port_bindings
Traceback (most recent call last):
  File "docker-compose", line 3, in <module>
  File "compose/cli/main.py", line 81, in main
  File "compose/cli/main.py", line 203, in perform_command
  File "compose/metrics/decorator.py", line 18, in wrapper
  File "compose/cli/main.py", line 1186, in up
  File "compose/cli/main.py", line 1182, in up
  File "compose/project.py", line 702, in up
  File "compose/parallel.py", line 108, in parallel_execute
  File "compose/parallel.py", line 206, in producer
  File "compose/project.py", line 688, in do
  File "compose/service.py", line 581, in execute_convergence_plan
  File "compose/service.py", line 503, in _execute_convergence_recreate
  File "compose/parallel.py", line 108, in parallel_execute
  File "compose/parallel.py", line 206, in producer
  File "compose/service.py", line 496, in recreate
  File "compose/service.py", line 615, in recreate_container
  File "compose/service.py", line 334, in create_container
  File "compose/service.py", line 941, in _get_container_create_options
  File "compose/service.py", line 1073, in _get_container_host_config
  File "docker/api/container.py", line 598, in create_host_config
  File "docker/types/containers.py", line 339, in __init__
docker.errors.InvalidArgument: "host" network_mode is incompatible with port_bindings
[48312] Failed to execute script docker-compose
```
To solve:

Its necessary downgrade the composer version to 1.27.0

```
sudo curl -L "https://github.com/docker/compose/releases/download/1.27.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

sudo chmod +x /usr/local/bin/docker-compose
```

---


