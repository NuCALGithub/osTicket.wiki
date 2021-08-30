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
`POST /api/http.php/tickets.reopen.json`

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
---
### Transfer Ticket
`POST /api/http.php/tickets.transfer.json`

Params:

ticket_id: Id of ticket to be reopened. (required)\
dept: Id of dept that ticket will transferred. (required)\
comments: Add internal note for transferring. (optional)

Example Request Body:
```JSON
{
    "ticket_id": 3,
    "dept": 1,
    "comments":"<p>TEXT HERE<\/p>"
}
```

Example Response:
```JSON
{
    "status_code": 200,
    "transfer": true
}
```
---
### Search Ticket
`GET /api/http.php/tickets.search.json`

Params:

page: Page of the search. (optional; Default: 1)\
limit: Maximum number of tickets in one page. (optional; Default: 25)\
criteria: Search criteria. (optional)

Least one of the params is required.

Example Request Body:
```JSON
{
    "page":"1",
    "limit":"10",
    "criteria":[
        ["created","before","2021-08-18 00:00:00 +03"],
        ["cdata__subject","contains","test"]
    ]
}
```

Example Response:
```JSON
{
    "total": 2,
    "result": [
        {
            "number": "886851",
            "ticket_id": 2,
            "source": "API",
            "ticket_pid": null,
            "flags": 0,
            "created": "2021-08-05 11:15:04",
            "cdata__subject": "Testing",
            "isoverdue": 1,
            "user__name": "Angry User",
            "cdata__priority": "2",
            "staff__firstname": null,
            "staff__lastname": null,
            "team__name": null,
            "team_id": 0,
            "2GkBZxz": 1,
            "_thread_count": 1,
            "_att_count": 0,
            "assignee": "Test Staff"
        },
        {
            "number": "930441",
            "ticket_id": 3,
            "source": "API",
            "ticket_pid": null,
            "flags": 0,
            "created": "2021-08-05 11:16:56",
            "cdata__subject": "Testing 12345",
            "isoverdue": 0,
            "user__name": "Angry User",
            "cdata__priority": "2",
            "staff__firstname": null,
            "staff__lastname": null,
            "team__name": null,
            "team_id": 0,
            "2GkBZxz": 1,
            "_thread_count": 4,
            "_att_count": 0,
            "assignee": "Test Staff"
        }
    ]
}
```
---
### Department Tickets
`GET /api/http.php/tickets.department.json`

Params:

page: Number of page. (optional; Default: 1)\
limit: Maximum number of tickets per page. (optional; Default: 25)\
dept_id: Department ID (required)

Example Request Body:
```JSON
{
    "page": "1",
    "limit": "10",
    "dept_id": "1"
}
```

Example Response
```JSON
{
    "total": 2,
    "result": [
        {
            "ticket_id": 2,
            "ticket_number": "886851",
            "subject": "Testing",
            "ticket_status": "Open",
            "statusId": 1,
            "priority": "normal",
            "priorityId": 2,
            "department": "Support",
            "create_timestamp": "2021-08-05 11:15:04",
            "user_name": "Angry User",
            "user_email": "angry@user.com",
            "user_phone": "(318) 555-8634 x123456",
            "source": "API",
            "due_timestamp": "2021-08-09 11:15:04",
            "close_timestamp": null,
            "help_topic": null,
            "last_message_timestamp": "2021-08-05 11:15:04",
            "last_response_timestamp": null,
            "assigned_to": [],
            "thread_entries": [
                {
                    "id": 1,
                    "pid": 0,
                    "thread_id": 2,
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
                    "created": "2021-08-05 11:15:04",
                    "updated": "0000-00-00 00:00:00"
                }
            ]
        },
        {
            "ticket_id": 3,
            "ticket_number": "930441",
            "subject": "Testing 12345",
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
            "due_timestamp": "2021-08-31 17:00:00",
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
    ]
}
```
---
### Organization Tickets
`GET /api/http.php/tickets.organization.json`

Params:

page: Number of page. (optional; Default: 1)\
limit: Maximum number of tickets per page. (optional; Default: 25)\
org_id: Organization ID (required)

Example Request Body:
```JSON
{
    "page": "1",
    "limit": "10",
    "org_id": "1"
}
```

Example Response
```JSON
{
    "total": 1,
    "result": [
        {
            "ticket_id": 38,
            "ticket_number": "348253",
            "subject": "Test Subject",
            "ticket_status": "Open",
            "statusId": 1,
            "priority": "normal",
            "priorityId": 2,
            "department": "Maintenance",
            "create_timestamp": "2021-08-17 20:34:23",
            "user_name": "Test User",
            "user_email": "test@user.com",
            "user_phone": "555-5555 x66",
            "source": "Phone",
            "due_timestamp": "2021-08-20 08:00:00",
            "close_timestamp": null,
            "help_topic": "Report a Problem",
            "last_message_timestamp": "2021-08-17 20:34:23",
            "last_response_timestamp": null,
            "assigned_to": [],
            "thread_entries": [
                {
                    "id": 49,
                    "pid": 0,
                    "thread_id": 38,
                    "staff_id": null,
                    "staff_name": null,
                    "user_id": 3,
                    "user_name": "Test User",
                    "type": "M",
                    "poster": "Test User",
                    "editor": null,
                    "source": "API",
                    "title": null,
                    "body": "<p>Test Body</p>",
                    "message": {
                        "body": "<p>Test Body</p>",
                        "type": "html",
                        "stripped_images": [],
                        "embedded_images": [],
                        "options": {
                            "strip-embedded": false,
                            "balanced": true
                        }
                    },
                    "format": "html",
                    "created": "2021-08-17 20:34:23",
                    "updated": "0000-00-00 00:00:00"
                }
            ]
        }
    ]
}
```