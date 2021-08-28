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
    "ticket_pid": null,
    "number": "930441",
    "user_id": 2,
    "user_email_id": 0,
    "status_id": 1,
    "dept_id": 1,
    "sla_id": 1,
    "topic_id": 10,
    "staff_id": null,
    "team_id": null,
    "email_id": 0,
    "lock_id": 0,
    "flags": 0,
    "sort": 0,
    "ip_address": "123.211.233.122",
    "source": "API",
    "source_extra": null,
    "isoverdue": 1,
    "isanswered": 0,
    "duedate": "2021-08-20 12:00:00",
    "est_duedate": "2021-08-20 14:12:26",
    "reopened": "2021-08-18 14:12:26",
    "closed": null,
    "lastupdate": "2021-08-18 14:12:26",
    "created": "2021-08-05 11:16:56",
    "updated": "2021-08-20 18:53:26"
}
```