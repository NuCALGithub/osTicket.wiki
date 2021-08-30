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
            ...
        },
        {
            "number": "930441",
            "ticket_id": 3,
            "source": "API",
            ...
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
            ...
        },
        {
            "ticket_id": 3,
            "ticket_number": "930441",
            "subject": "Testing 12345",
            "ticket_status": "Open",
            ...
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
            ...
        }
    ]
}
```
---
### Add Note to Tickets
`POST /api/http.php/tickets.note.json`

Params:

ticket_id: Ticket ID to post note. (required)\
staffUserName: Username of the staff that posts the note. (optional; Default: API)\
staff_id: Staff ID that posts the note. (optional; Default: API)\
title: Title of the note. (required)\
note: Body of the note. (required)

One of staffUserName or staff_id is sufficent to make a staff post the note.

Example Request Body:
```JSON
{
    "ticket_id": "3",
    "staff_id": "2",
    "title": "Test Title",
    "note": "Test Note"
}
```

Example Response
```JSON
{
    "ticket_id": 3,
    "staff_id": 2,
    "isPosted": true,
    "postedNote": {
        "id": 79,
        "pid": 0,
        "thread_id": 3,
        "staff_id": 2,
        "staff_name": "Test Staff",
        ...
    }
}
```
---
### Reply Tickets
`POST /api/http.php/tickets.reply.json`

Params:

ticket_id: Ticket ID to post note. (required)\
staffUserName: Username of the staff that posts the note. (required)\
staff_id: Staff ID that posts the note. (required)\
reply-to: Specify the emails to reply. (optional; Default: all)\
title: Title of the note. (optional)\
response: Body of the reply. (required)\
sigrature: Set desired signature to reply. (optional; Default: none)\
from-email-id: Choose staff email to reply. (optional; Default: 1)

One of staffUserName or staff_id is sufficent to make a staff reply the ticket.

Example Request Body:
```JSON
{
    "ticket_id": "3",
    "staff_id": "2",
    "reply-to": "all",
    "title": "Test Title",
    "response": "Test Response",
    "signature": "none",
    "from-email-id": "1"
}
```

Example Response
```JSON
{
    "ticket_id": 3,
    "staff_id": 2,
    "isPosted": true,
    "postedReply": {
        "id": 87,
        "pid": 2,
        "thread_id": 3,
        "staff_id": 2,
        ...
    }
}
```
---
### Ticket Threads
`POST /api/http.php/tickets.thread.json`

Params:

thread_id: Thread ID to take action. (required)\
staffUserName: Username of the staff that takes the action. (required)\
staff_id: Staff ID that takes the action. (required)\
title: Title of the thread. (optional)\
body: Body of the thread. (required)\
action: Action to take (edit,resend,edit_resend,delete,getThread). (required)

One of staffUserName or staff_id is sufficent to make a staff take action.

Example Request Body:
```JSON
{
    "thread_id": "87",
    "staff_id": "3",
    "title": "Test Title",
    "body": "Test Body",
    "action": "edit"
}
```

Example Response
```JSON
{
    "action": "edit",
    "status": "edited",
    "thread_id": 91,
    "thread": {
        "id": 91,
        "pid": 87,
        "thread_id": 3,
        "staff_id": 2,
        ...
    }
}
```
---
### Delete Ticket
`DELETE /api/http.php/tickets.delete.json`

Params:

thread_id: Thread ID to take action. (required)

Example Request Body:
```JSON
{
    "ticket_id": "8"
}
```

Example Response
```JSON
{
    "deleted": true,
    "ticket_id": 8
}
```