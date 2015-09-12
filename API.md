На сервере есть события сокетов такие как:
Как вызывать или слушать событи и какие они бывают 

1 join - событие вызывается на клиенте, для изменения комнаты и количества пользователей в комнате
Пример использования отправка: 
```javascript
    this.socket.emit('join', {
        newRoom: room
    });
```
 2 message - стандартное событие сокета 
Пример использования : 
    Отправка
```javascript
    this.socket.emit('message', message);
```
// Вывод полученных сообщений
   Прослушивание
```javascript
    socket.on('message', function (message) {
        var newElement = $('<div></div>').text(message.text);
        $('#messages').append(newElement);
    }); 
```
3 rooms - событие возвращает объект io.sockets.manager.rooms
// Вывод списка доступных комнат
    прослушивание : 
```javascript
    socket.on('rooms', function(rooms) {
        $('#room-list').empty();
        for(var room in rooms) {
            room = room.substring(1, room.length);
            if (room != '') {
                $('#room-list').append(divEscapedContentElement(room));
            }
        }

        // Разрешено щелкнуть на имени комнаты, чтобы изменить ее
        $('#room-list div').click(function() {
            chatApp.processCommand('/join ' + $(this).text());
            $('#send-message').focus();
        });
    });
```
4 nameAttempt - событие изменение ника пользователя , на сервере происходит перезапись ника в пользователя
```javascript
case 'nick':
            words.shift();
            var name = words.join(' ');
            // Обработка попыток изменения имени пользователя чата
            this.socket.emit('nameAttempt', name);
            break;
```
5 joinResult - событие возвращает объект вида {room: "%room%"}, обновляет список комнат
Пример использования : 
прослушивание
```javascript
socket.on('joinResult', function(result) {
        $('#room').text(result.room);
        $('#messages').append(divSystemContentElement('Вы поменяли комнату.'));
    });
```
6 nameResult - событие генерируется (вызываетя при подключении)на сервере. Возвращает объект типа {name:"%Имя%", "success":boolean}
Пример использования: 
прослушивание
```javascript
 socket.on('nameResult', function(result) {
        var message;

        if (result.success) {
            message = 'You are now known as ' + result.name + '.';
        } else {
            message = "error connetcting!";
        }
        $('#messages').append(divSystemContentElement(message));
    });
```

7 disconnect - событие вызывается при отключении пользователя от сервера (закрытие вкладки)
```javascript
   socket.on("disconnect", function(){
        console.log("client disconnected from server");
    });
```
