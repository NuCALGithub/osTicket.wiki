Welcome to the osTicket API wiki!

`POST /api/http.php/tickets.create.json` Ticket Create:

Params:

Alert: Bool; value to set ticket alert or not.\
Autorespond: Bool; value to give auto respond to ticket.\
Source: String; Tickets creation source. Possible values: API,Web,Phone,Email,Other.\
Name: String; Ticket creaters name.\
Email: String; Ticket creaters email.\
Phone: String; Ticket creaters phone.\
Subject: String; Subject of ticket.\
IP: String; IP of creator.\
Message: String; Tickets body.

Example Request Body:
```JSON
{
   "alert": true,
    "autorespond": true,
    "source": "API",
    "name": "Angry User",
    "email": "angry@user.com",
    "phone": "123456789",
    "subject": "Testing",
    "ip": "123.123.123.123",
    "message": "data:text/html,MESSAGE <b>HERE</b>"
}
```

