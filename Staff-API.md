### Get Staff
`GET /api/http.php/staff.get.json`

Params:

staff_id: Id of staff.\
staffUserName: Username of staff.\
One of staff_id or staffUsername required.

Example Request Body
```JSON
{
    "staff_id": "2"
}
```

Example Response Body
```JSON
{
    "staff_id": 2,
    "staff_username": "teststaff",
    "staff_name": "Test Staff",
    "dept_id": 1,
    "dept_name": "Support",
    "role_id": 2,
    "role_name": "Expanded Access",
    "email": "321@123.com",
    "phone": "589549513",
    "locale": null,
    "user_name": "Test Staff",
    "active": true,
    "admin": false,
    "permissions": {
        "user.create": 1,
        "user.delete": 1,
        "user.edit": 1,
        ...
    },
    "extra": null
}
```
---
### Get Staff Tickets
`GET /api/http.php/staff.get.json`

Params:

page: Requested page for staff tickets.\
limit: Maximum number of tickets per page.\
staff_id: Id of staff.\
staffUserName: Username of staff.\
One of staff_id or staffUsername required.

Example Request Body
```JSON
{
    "staff_id": 1,
    "limit": 50,
    "page": 1
}
```

Example Response Body
```JSON
{
    "total": 3,
    "staff_id": 1,
    "result": [
        {
            "ticket_id": 3,
            "ticket_number": "930441",
            "subject": "Testing 12345",
            "ticket_status": "Open",
            ...
        },
        {
            "ticket_id": 8,
            "ticket_number": "923746",
            "subject": "Testing 14",
            "ticket_status": "Open",
            ...
        },
        {
            "ticket_id": 37,
            "ticket_number": "181321",
            "subject": "Testing 39",
            "ticket_status": "Open",
            ...
        }
    ]
}
```