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