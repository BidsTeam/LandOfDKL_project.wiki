Добро пожаловать в LandOfDKL wiki!

Сервер может обрабатывать следующие запросы:

//TODO написать информацию об основных запросах 

Сервер способен создавать сокет для чата:

Для создания сокета - обращаться надо по адресу /chat

Формат данных на вход для отправки сообщения всем

    {
       "action" : "public_message",
       "message":"hello there"
    }

action - определяет тип действия


Ответ сервера

     {
        "body":
        {
            "author":"author_name",
            "message":"message text"
        },
        "action" : "public_message"
    } 

Отправка приватного сообщения

    {  
       "action" : "private_message",
       "recevierName":"username",
       "message":"private message text"
    }

Ответ на приватное сообщение

    {
        "body":
        {
            "author":"author_name",
            "message":"message text"
        },
        "action" : "private_message"
    } 

Запрос на поиск новой игры

    {  
       "action":"find_game"
    }

Ответ сервера (только после успешно найденной игры, до этого возможность поиска блокируется, должна быть заглушка на уровне фронтэнда)

    {
        "gameID":2,
        "opponent_name":"blabla",
        "action":"new_game"
    }

После окончания игры присылается такой ответ: 

    {
        "game_result":"winner",
        "action":"game_over"
    }

Выбор действия в игре (камень, ножницы, бумага) : 

    {  
       "action":"game_action",
       "game_action":"set_action",
       "chosen_action":"rock"
    }

После того как один из пользователей выбирает своё действие, оба пользователя узнают о том, что этот пользователь сделал выбор (без раскрытия, что это был за выбор) : 

    {
        "action":"game_action_set",
        "is_setter":true
    }

После того, как оба пользователя сделали свой выбор, оба выбора раскрываются для каждого пользователя: 

    {
        "user_action":"rock",
        "action":"game_action_reveal",
        "opponent_action":"rock"
    }

