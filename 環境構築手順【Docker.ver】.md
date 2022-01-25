### Dockerを使う場合

以下のコマンドを実行

```
$ cp config/database.yml.docker config/database.yml
$ docker-compose run --rm web bundle exec rails db:create
$ docker-compose run --rm web bundle exec rails db:migrate
$ docker-compose up -d
```

#### イメージを再構築したい場合
```
$ docker-compose build --no-cache
```