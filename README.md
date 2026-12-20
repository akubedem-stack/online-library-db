# Online Library APP

Учебный проект по дисциплине "Базы данных". Система учёта выдачи электронных книг читателям.

## Название и описание проекта

Online Library APP — backend-приложение для онлайн-библиотеки. Оно позволяет:

* вести каталог книг (название, ISBN, издательство, год, язык, формат, страницы);
* хранить информацию об авторах и привязывать их к книгам;
* управлять иерархией разделов каталога;
* оформлять выдачи (заявки) и платежи;
* управлять прайс-листами и читателями.

Проект решает задачу централизованного учёта электронных книг, читателей и выдач.

## Инструкции по установке

1. Клонируйте репозиторий:
git clone https://github.com/akubedem-stack/online-library-db.git
cd online-library-project

2. Установите зависимости:
npm install

3. Запустите приложение через Docker Compose:
docker compose up -d --build

Приложение будет доступно по адресу http://localhost:8081

## Использование

| Метод | URL | Описание |
|-------|-----|----------|
| POST | /api/books | создать книгу |
| GET | /api/books | список книг |
| GET | /api/books/:id | книга по id |
| PUT | /api/books/:id | обновить книгу |
| DELETE | /api/books/:id | удалить книгу |
| GET | /api/books/:id/sectionname | название раздела книги |

Интерактивная документация API (Swagger UI): http://localhost:8081/api-docs

## Контактная информация

* Автор: Якуб Эдем
* Группа: И-1-25
* GitHub: https://github.com/akubedem-stack

## Благодарности

* Express
* Sequelize
* PostgreSQL
* Swagger UI Express
* Swagger JSDoc
