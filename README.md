# Nashi App Center API

NestJS API каталога приложений. Посетитель просматривает карточки, а администратор управляет их содержимым и порядком и загружает иллюстрации. [Клиент каталога](https://github.com/K0rzet/nashi-app-center-front-react) показывает карточки и форму редактирования.

## Контракт карточки

Например, для вымышленного приложения:

```json
{
  "name": "Демо-блокнот",
  "description": "Собирает короткие заметки",
  "icon": "/uploads/projects/notebook.png",
  "screenshots": [],
  "category": "Инструменты",
  "orderNumber": 1
}
```

- `GET /applications` и `GET /applications/:id` читают каталог.
- `POST /applications`, `PATCH /applications/:id`, `PATCH /applications/:id/order` и `DELETE /applications/:id` требуют роли администратора.
- Имена полей описаны в [DTO](src/application/dto/create-application.dto.ts); методы и роли в [контроллере](src/application/application.controller.ts).

### Тестовая загрузка

В отдельном тестовом окружении отправьте созданную вами картинку как `multipart/form-data`: `POST /files?folder=projects`, поле `files`, с авторизацией тестового администратора. Используйте `url` из ответа для карточки и проверьте её через GET. [Контроллер загрузки](src/file/file.controller.ts) описывает параметры. Не используйте рабочие токены и настоящие материалы пользователей.

## Локальная разработка

Node.js 20, Yarn 1 и отдельная PostgreSQL. Значения передавайте через окружение оболочки, не через файл в Git.

| Переменная | Назначение |
|---|---|
| `DATABASE_URL` | Подключение Prisma к тестовой базе. |
| `JWT_SECRET` | Уникальный локальный секрет подписи. |
| `BOT_TOKEN` | Токен отдельного тестового бота для текущего полного сервера. |
| `MIXPANEL_TOKEN` | Токен отдельного тестового проекта аналитики для текущего полного сервера. |
| `URL` | Адрес тестового веб-приложения для кнопки Telegram. |

```bash
yarn install --frozen-lockfile
yarn prisma generate
yarn prisma migrate deploy
yarn build
yarn start:dev
```

Swagger открыт на `http://localhost:3953/api`. Команда тестового набора: `yarn test --runInBand`. Сервер инициализирует [Telegram](src/telegram/telegram.module.ts) и [Mixpanel](src/mixpanel/mixpanel.service.ts) при штатном запуске. Для просмотра сценария без интеграций используйте [отдельный мок-каталог клиента](https://github.com/K0rzet/nashi-app-center-front-react#демо-без-telegram); не запускайте сервер с рабочими ключами для показа.
