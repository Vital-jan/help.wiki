bot name: Mybot
bot nikname: Mybot_bot
token: #####:###################
chat_id: -#########

Запрос к telegram api віглядит так:
// https://api.telegram.org/bot#####################################/sendMessage?chat_id=$$$$$$$$$$$&text=
где
	######## - токен вашего робота (см. ниже)
	$$$$$ - id чата (см. ниже)

Пример:
// https://api.telegram.org/bot#####:################################/sendMessage?chat_id=-#######&text=Строка1%0aСтрока2

Перевод строки для telegram: "%0A" (\n не работает)

***

Пошаговая инструкция:

Заходим в телеграм.
В поиске набираем @botfather, запускаем.
Пишем команду /newbot, для создания нового бота.
Придумываем имя бота.
Придумываем ник бота.
Если все прошло успешно, то увидите поздравления и токен вашего бота:
12345678:sfvdfvdfsvdfsvdf0sdf5dsfvsd
Теперь нужно найти своего бота в поиске, указав его ник и нажать «Start», чтобы активировать его.
После этого, нужно создать групповой чат, в который будут приходить заявки и пригласить туда нашего бота. 
На данный момент у нас есть бот, мы знаем его токен, есть чат, в который будут приходить сообщения, и нам осталось узнать только id чата.
Для этого, напишем в чате:

/join @ник_бота
А затем, в браузере введем:

https://api.telegram.org/botXXXXXXXXXXXXXXXXXXXXXXX/getUpdates
где, XXXXXXXXXXXXXXXXXXXXXXX — токен вашего бота, полученный ранее.

Если все ок, получаем json, который содержит chat.id, необходимый для запроса.

// https://api.telegram.org/bot######:##########################/getUpdates

{
  "ok": true,
  "result": [
    {
      "update_id": ######,
      "message": {
        "message_id": 5,
        "from": {
          "id": ######,
          "is_bot": false,
          "first_name": "XXXX",
          "language_code": "uk"
        },
        "chat": {
          "id": -######,
          "title": "TTTTTTTTT",
          "type": "group",
          "all_members_are_administrators": true
        },
        "date": 1567434735,
        "text": "/join @Mybot_bot",
        "entities": [
          {
            "offset": 0,
            "length": 5,
            "type": "bot_command"
          },
          {
            "offset": 6,
            "length": 12,
            "type": "mention"
          }
        ]
      }
    }
  ]
}
 
 1. Создаем канал
 2. Добавляем робота
 3. Делаем его админом канала
 4. Отправляем команду http://........./deletewebhook, затем getupdates
 в полученном json:
 группа:
 "chat": {
          "id": -########,
          "title": "TTTTTTT",
          "type": "group",
          "all_members_are_administrators": true
канал:
"chat": {
          "id": #######,
          "first_name": "Vvvvvv",
          "username": "nnnnnnn",
          "type": "private"
		  