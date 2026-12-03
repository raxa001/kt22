# Library Project (Java + Docker Compose)

Учебный проект: 3 Java-сервиса и PostgreSQL.

## Сервисы
- auth_service (8081) - Авторизация
- books_service (8082) - Каталог книг
- loans_service (8083) - Выдача книг
- db (PostgreSQL) - База данных

## Запуск
docker compose up --build -d

## Проверка
curl http://localhost:8081/login
curl http://localhost:8082/books
curl http://localhost:8083/issue
