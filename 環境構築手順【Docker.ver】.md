#### Dockerを使う場合
```
$ cp config/database.yml.docker config/database.yml
$ docker-compose run --rm web bundle exec rails db:create
$ docker-compose run --rm web bundle exec rails db:migrate
$ docker-compose up -d
```