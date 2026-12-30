# secure-api-lab

Навчальний REST API на Node.js та Express для роботи з документами та списком співробітників. Доступ до ресурсів мають лише аутентифіковані користувачі, а список співробітників доступний тільки адміністраторам.

Аутентифікація, авторизація за ролями та логування запитів реалізовані окремими middleware. Дані зберігаються в пам'яті (`data.js`), тому після перезапуску сервера всі зміни скидаються.

Репозиторій: https://github.com/DaraGinger/secure-api-lab

## Встановлення та запуск

Потрібен Node.js 18 або новіший.

```bash
npm install
npm start
```

Сервер запускається на http://localhost:3000.

## Тестовий клієнт

Коли сервер запущений, виконайте в іншому терміналі:

```bash
npm test
```

## Аутентифікація

Захищені ендпоінти очікують заголовки `X-Login` та `X-Password`.

| Логін | Пароль | Роль |
|---|---|---|
| `user1` | `password123` | user |
| `admin1` | `password123` | admin |

## Ендпоінти

| Метод та URL | Опис | Заголовки | Тіло запиту | Коди відповіді |
|---|---|---|---|---|
| `GET /` | Перевірка, що сервер працює | не потрібні | — | `200` успіх |
| `GET /documents` | Список документів | `X-Login`, `X-Password` | — | `200` успіх; `401` невірні або відсутні дані входу |
| `POST /documents` | Створення документа | `X-Login`, `X-Password`, `Content-Type: application/json` | `{"title": "Test Doc", "content": "..."}` | `201` створено; `400` немає `title` або `content`; `401` не аутентифіковано |
| `DELETE /documents/:id` | Видалення документа за id | `X-Login`, `X-Password` | — | `204` видалено; `401` не аутентифіковано; `404` документ не знайдено |
| `GET /employees` | Список співробітників | `X-Login`, `X-Password` (роль admin) | — | `200` успіх; `401` не аутентифіковано; `403` недостатньо прав |

Запит на неіснуючий маршрут повертає `404`.

## Демонстрація роботи в Postman

### 401 Unauthorized: `GET /documents` без заголовків

![401](docs/401.png)

### 200 OK: `GET /documents` як user1

![200 user](docs/200-user.png)

### 403 Forbidden: `GET /employees` як user1

![403](docs/403.png)

### 200 OK: `GET /employees` як admin1

![200 admin](docs/200-admin.png)

### 201 Created: `POST /documents`

![201](docs/201.png)

### 400 Bad Request: `POST /documents` без title

![400](docs/400.png)

### 204 No Content: `DELETE /documents/1`

![204](docs/204.png)

### 404 Not Found: `GET /non-existent`

![404](docs/404.png)
