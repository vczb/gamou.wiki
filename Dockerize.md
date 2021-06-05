
IN PROGRESS...

Build the container

```
docker-compose -up --build
```

Create a database and run the migrations
```
docker exec -it gamou_web rails db:create
docker exec -it gamou_web rails db:migrate
```
docker exec -it gamou_web  bundle exec rails webpacker:install
