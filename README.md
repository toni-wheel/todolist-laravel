# To-Do API (Тестовое задание Effective Mobile)

Простой REST API для управления списком задач (To-Do List) на Laravel.

## Стек

- PHP
- Laravel
- MySQL

## Установка

1. Клонируем проект:

```bash
git clone <репозиторий>
cd todolist-laravel
```

2. Устанавливаем зависимости:

```bash
composer install
```

3. Настраиваем базу данных в `.env`:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=todo_app
DB_USERNAME=root
DB_PASSWORD=
```

4. Применяем миграции:

```bash
php artisan migrate
```

5. Запускаем сервер:

```bash
php artisan serve
```

## API маршруты

| Метод  | URL             | Описание                                     |
| ------ | --------------- | -------------------------------------------- |
| GET    | /api/tasks      | Просмотр всех задач                          |
| GET    | /api/tasks/{id} | Просмотр одной задачи                        |
| POST   | /api/tasks      | Создание задачи (title, description, status) |
| PUT    | /api/tasks/{id} | Обновление задачи                            |
| DELETE | /api/tasks/{id} | Удаление задачи                              |

## Примеры задач

**Задача 1**

```json
{
    "title": "Сделать тестовое задание",
    "description": "Разработать простой To-Do API на Laravel",
    "status": "pending"
}
```

**Задача 2**

```json
{
    "title": "Протестировать API",
    "description": "Создать, обновить и удалить задачи через Postman",
    "status": "pending"
}
```

## Проверка API

- Использовать Postman или любой REST-клиент.
- Создать задачи → Просмотреть → Обновить → Удалить.

## Особенности

- Валидация данных: `title` обязателен, `status` только `pending|in_progress|completed`.
- Поля: `title`, `description`, `status`, `created_at`, `updated_at`.
- Все маршруты доступны через `/api/tasks`.

## Скриншоты

![Screenshot 1](screens/Screenshot_1.png)
![Screenshot 2](screens/Screenshot_2.png)
![Screenshot 3](screens/Screenshot_3.png)
![Screenshot 4](screens/Screenshot_4.png)
![Screenshot 5](screens/Screenshot_5.png)

Автор: Антон Колесников
