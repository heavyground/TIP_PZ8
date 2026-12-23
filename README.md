# pz8-mongo

REST-сервис на Go с MongoDB: коллекция notes.

## Требования

- Go 1.21+
- Docker
- curl/Postman

## Запуск

docker compose up -d
copy .env.example .env
go run ./cmd/api

## Маршруты

- POST /api/v1/notes — создать
- GET /api/v1/notes?q=&limit=&skip= — список + поиск по заголовку
- GET /api/v1/notes/{id} — получить по id
- PATCH /api/v1/notes/{id} — частично обновить
- DELETE /api/v1/notes/{id} — удалить

## Примеры запросов

curl.exe -X POST http://localhost:8080/api/v1/notes -H "Content-Type: application/json" -d "{\"title\":\"First note\",\"content\":\"Hello Mongo!\"}"
curl.exe "http://localhost:8080/api/v1/notes?limit=5&skip=0&q=first"
curl.exe http://localhost:8080/api/v1/notes/<id>
curl.exe -X PATCH http://localhost:8080/api/v1/notes/<id> -H "Content-Type: application/json" -d "{\"content\":\"Updated content\"}"
curl.exe -i -X DELETE http://localhost:8080/api/v1/notes/<id>