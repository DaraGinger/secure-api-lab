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
<img width="1077" height="557" alt="image" src="https://github.com/user-attachments/assets/c64b155e-3c4f-4358-9c47-51ebb74dceb0" />

### 200 OK: `GET /documents` як user
<img width="960" height="853" alt="image" src="https://github.com/user-attachments/assets/6628f349-fac1-4eba-8e10-bee559a661d0" />

### 403 Forbidden: `GET /employees` як user
<img width="1042" height="652" alt="image" src="https://github.com/user-attachments/assets/b012fbf7-148e-42b4-8047-a51e24510910" />

### 200 OK: `GET /employees` як admin1
<img width="1115" height="742" alt="image" src="https://github.com/user-attachments/assets/bef37200-bc8b-4174-a63a-ea3260f9a466" />

### 201 Created: `POST /documents`
<img width="956" height="647" alt="image" src="https://github.com/user-attachments/assets/dcc0230f-7e89-426e-b0de-efde0015454c" />

### 400 Bad Request: `POST /documents` без title
<img width="1086" height="625" alt="image" src="https://github.com/user-attachments/assets/6bb43839-e055-467b-a7f5-be204a20141e" />

### 204 No Content: `DELETE /documents/1`
<img width="1117" height="527" alt="image" src="https://github.com/user-attachments/assets/8b9a66f5-c664-4529-a2eb-f7e1f9db762e" />

### 404 Not Found: `GET /non-existent`
<img width="1092" height="851" alt="image" src="https://github.com/user-attachments/assets/f1226af0-2ee1-49de-8865-c3c149a3e214" />

