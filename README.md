# Запуск

```sh
docker compose up -d
```

# Проверка результата

```sh
curl -sL http://localhost:80/
```

# Схема работы

-> `Nginx :80` -> `python http.Server :8080`
