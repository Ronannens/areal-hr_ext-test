Веб-приложение для специалиста по кадрам: учёт сотрудников в нескольких организациях (организации, отделы, должности, сотрудники, файлы, кадровые операции, история изменений, управление пользователями).



Операционная система - Windows 11 с WSL2 и Docker Desktop
IDE - WebStorm
Клиент БД - DBeaver (запасной вариант - встроенные инструменты БД в WebStorm)
Система контроля версий - Git, хостинг - GitHub
Схема БД - Draw.io ('docs/db-schema.drawio')
Frontend - Vue.js 3.5, Quasar, Vite
Backend - Node.js 22, NestJS 10
База данных - PostgreSQL 17
Контейнеризация - Docker, Docker Compose
Документация - VitePress

bash
cp .env.example .env
docker compose up -d db
docker compose ps
docker compose logs -f db
docker compose down



Параметры подключения задаются в '.env' (шаблон - '.env.example'). Файл '.env' в репозиторий не попадает.

Структура проекта



areal-hr\_ext-test/
api/
migrations/
app/
containers/
api/Dockerfile
app/Dockerfile
docs/
.gitignore
.env
.env.example
docker-compose.yml
README.md



Схема базы данных:

Схема лежит в 'docs/db-schema.drawio'. Открыть её можно на https://app.diagrams.net или в плагине Draw.io для IDE.

Основные сущности: 'organizations', 'departments' (самосвязь по 'parent\_id'), 'positions', 'employees', 'files' (сканы паспорта, связь многие к одному с сотрудником), 'hr\_operations', 'change\_history', 'users', 'roles'. Во всех таблицах данных есть поле 'deleted\_at' для мягкого удаления.

