### Get Ticket
`GET /api/http.php/tickets.get.json`

Params:

ticket_id: Ticket Id for the ticket. (Required).

Example Request Body:
```JSON
{
    "ticket_id": 3
}
```

Example Response:
```JSON
{
    "ticket_id": 3,
    "ticket_number": "930441",
    "subject": "Testing",
    "ticket_status": "Open",
    "statusId": 1,
    "priority": "normal",
    "priorityId": 2,
    "department": "Support",
    "create_timestamp": "2021-08-05 11:16:56",
    "user_name": "Angry User",
    "user_email": "angry@user.com",
    "user_phone": "(318) 555-8634 x123456",
    "source": "API",
    "due_timestamp": "2021-08-20 12:00:00",
    "close_timestamp": null,
    "help_topic": "Report a Problem",
    "last_message_timestamp": "2021-08-05 11:16:56",
    "last_response_timestamp": null,
    "assigned_to": [],
    "thread_entries": [
        {
            "id": 2,
            "pid": 0,
            "thread_id": 3,
            "staff_id": null,
            "staff_name": null,
            "user_id": 2,
            "user_name": "Angry User",
            "type": "M",
            "poster": "Angry User",
            "editor": null,
            "source": "API",
            "title": "Testing",
            "body": "MESSAGE <b>HERE</b>",
            "message": {
                "body": "MESSAGE <b>HERE</b>",
                "type": "html",
                "stripped_images": [],
                "embedded_images": [],
                "options": {
                    "strip-embedded": false,
                    "balanced": true
                }
            },
            "format": "html",
            "created": "2021-08-05 11:16:56",
            "updated": "0000-00-00 00:00:00"
        }
    ]
}
```
---
### Assign Ticket
`POST /api/http.php/tickets.assign.json`

Params:

ticket_id: Id of to be assigned ticket (required)\
staff_id: Id of assignee.\
staffUserName: Username of assignee.\
One of staff_id or staffUsername required.

Example Request Body
```JSON
{
    "ticket_id": "3",
    "staff_id": "2"
}
```

Example Response Body
```JSON
{
    "assigned": true,
    "ticket": "9",
    "staff_id": 2,
    "staff_name": "Test Staff"
}
```
---
### Close Ticket
`POST /api/http.php/tickets.close.json`

Params:

ticket_id: Id of ticket to be closed. (required)

Example Request Body:
```JSON
{
    "ticket_id": "3"
}
```

Example Response:
```JSON
{
    "changed": true,
    "state": "closed",
    "ticket_id": 3
}
```
---
### Reopen Ticket
`POST /api/http.php/tickets.close.json`

Params:

ticket_id: Id of ticket to be reopened. (required)

Example Request Body:
```JSON
{
    "ticket_id": "3"
}
```

Example Response:
```JSON
{
    "changed": true,
    "state": "open",
    "ticket_id": 3
}
```