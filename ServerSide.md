Настройка `server/config/config.json`

mongo database `server/db`

Обработка ошибок `server/error`

Логика приложения должна лежать в `server/lib`

Посредники вызываемые при работе приложения в определенном порядке `server/middleware`(нужно явно куазывать в `server/server.js`)
```
app.use(require('./middleware/loadUser'));
```

Модели спроектированные в mongoose папка `server/models`

Роутинг и обработка запросов `server/routes/index.js`

Логика работы сервера (сокетная) `server/socket/index.js`

обработчики событий лежат в папке `server/socket/types` , где названия файла - обработчик событий сущности (socket)

`server/server.js` - главный файл сервера 

`server/app.js` - файл запускающий сервер 

## Файловая структура backend части
```
├── serever
│   ├── config
│       ├── config.json
│       ├── index.js
│   ├── db (database mongo)
│   ├── error
│       ├── index.js
│   ├── lib
│       ├── database
│           ├── mongoose.js
│           ├── sessionStore.js
│       ├── controllers.js
│       ├── log.js
│       ├── passport.js
│   ├── middleware
│       ├── checkAuth.js
│       ├── loadUser.js
│       ├── sendHttpError.js
│   ├── models
│       ├── channel.js
│       ├── message.js
│       ├── messageread.js
│       ├── messagetype.js
│       ├── user.js
│   ├── node_modules
│   ├── routes
│       ├── index.js
│       ├── frontpage.js
│       ├── login.js
│       ├── logout.js
│       ├── register.js
│   ├── socket
│       ├── types
│           ├── user.js
│           ├── room.js
│           ├── contact.js
│           ├── disconnect.js
│       ├── index.js
│   ├── server.js
│   ├── app.js

```