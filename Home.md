Добро пожаловать в LandOfDKL wiki!

Сервер может обрабатывать следующие запросы:

//TODO написать информацию об основных запросах 

Сервер способен создавать сокет для чата:

Для создания сокета - обращаться надо по адресу /chat

Формат данных на вход для отправки сообщения всем

    {
       "status":0,
       "message":"hello there"
    }

status - определяет тип сообщения

0 : Общее сообщение 

1 : Приватное сообщение

Ответ сервера

     {
        "body":
        {
            "author":"author_name",
            "message":"message text"
        },
        "status":0
    } 

Отправка приватного сообщения

    {  
       "status":1,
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
        "status":0
    } 




