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
server
├── config
│   ├── develop.config.json
│   ├── index.js
│   └── production.config.json
├── db
│   ├── journal
│   ├── local.0
│   ├── local.ns
│   ├── mongod.lock
│   ├── test.0
│   └── test.ns
├── error
│   └── index.js
├── lib
│   ├── channelstatus.js
│   ├── database
│   │   ├── mongoose.js
│   │   └── sessionStore.js
│   ├── getsystemmessage.js
│   ├── log.js
│   ├── passport.js
│   ├── sendselfsockets.js
│   └── sendtoall.js
├── middleware
│   ├── checkAuth.js
│   ├── loadUser.js
│   └── sendHttpError.js
├── models
│   ├── channel.js
│   ├── message.js
│   ├── messagetype.js
│   └── user.js
├── routes
│   ├── chat.js
│   ├── frontpage.js
│   ├── index.js
│   ├── login.js
│   ├── logout.js
│   └── register.js
├── server.js
├── socket
│   ├── index.js
│   └── types
│       ├── channel.js
│       ├── constants
│       │   ├── channel.js
│       │   └── user.js
│       ├── handler
│       │   ├── channel.js
│       │   ├── helper.js
│       │   └── user.js
│       └── user.js
└── templates
    ├── blocks
    │   ├── chat-input.jade
    │   ├── chat-window.jade
    │   ├── head.jade
    │   └── message.jade
    ├── error.jade
    ├── index.jade
    ├── layouts
    │   └── default.jade
    ├── login.jade
    └── register.jade

```