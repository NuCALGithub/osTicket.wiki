### Get Role
`POST /api/http.php/role.get.json`

Params:

role_id: Role Id. (optional).\
page: Page number for requested roles.(optional; Default: 1)\
limit: Maximum number of roles per page.(optional; Default: 25)

If given a role id return details of that role else returns array of roles.

Example Request Body:
```JSON
{
    "role_id": 1
}
```

Example Response:
```JSON
{
    "role_id": 1,
    "role_name": "All Access",
    "flags": 1,
    "permissions": {
        "ticket.assign": 1,
        "ticket.close": 1,
        "ticket.create": 1,
        "ticket.delete": 1,
        "ticket.edit": 1,
        ...
    },
    "notes": "<p>Role with unlimited access</p>"
}
```

Example Request Body 2:
```JSON
{
    "page": 1,
    "limit": 50
}
```

Example Response 2:
```JSON
{
    "total": 4,
    "result": [
        {
            "role_id": 1,
            "role_name": "All Access",
            "flags": 1,
            "permissions": {
                "ticket.assign": 1,
                "ticket.close": 1,
                "ticket.create": 1,
                "ticket.delete": 1,
                "ticket.edit": 1,
                ...
            },
            "notes": "<p>Role with unlimited access</p>"
        },
        {
            "role_id": 2,
            "role_name": "Expanded Access",
            "flags": 1,
            "permissions": {
                "ticket.assign": 1,
                "ticket.close": 1,
                "ticket.create": 1,
                "ticket.edit": 1,
                ...
            },
            "notes": "Role with expanded access"
        },
        {
            "role_id": 3,
            "role_name": "Limited Access",
            "flags": 1,
            "permissions": {
                "ticket.assign": 1,
                "ticket.create": 1,
                "ticket.link": 1,
                ...
            },
            "notes": "<p>Role with limited access</p>"
        },
        {
            "role_id": 4,
            "role_name": "View only",
            "flags": 1,
            "permissions": [],
            "notes": "Simple role with no permissions"
        }
    ]
}
```
---
### Permissions
All possible permissions are:
```JSON
[
    "ticket.assign",
    "ticket.close",
    "ticket.create",
    "ticket.delete",
    "ticket.edit",
    "thread.edit",
    "ticket.link",
    "ticket.markanswered",
    "ticket.merge",
    "ticket.reply",
    "ticket.refer",
    "ticket.release",
    "ticket.transfer",
    "task.assign",
    "task.close",
    "task.create",
    "task.delete",
    "task.edit",
    "task.reply",
    "task.transfer",
    "canned.manage"
]
```
---
### Create Role
`POST /api/http.php/role.create.json`

Params:

name: Role name. (required).\
perms: Array that includes role permissions.(required)\
notes: Notes for that role.(optional)

Example Request Body:
```JSON
{
    "name":"Test Role",
    "notes":"<p>Test Role Note<\/p>",
    "perms":[
        "ticket.assign",
        "ticket.close",
        "ticket.create",
        "ticket.delete",
        ...
    ]
}
```

Example Response:
```JSON
{
    "created": true,
    "role_id": 8
}
```
---
### Update Role
`POST /api/http.php/role.update.json`

Params:

role_id: Id of role to update.(required)\
name: Role name. (optional; Default: name in use).\
perms: Array that includes role permissions.(optional; Default: perms in use)\
notes: Notes for that role.(optional)

Example Request Body:
```JSON
{
    "role_id": 8,
    "name":"Test Role",
    "notes":"<p>Test Role Note<\/p>",
    "perms":[
        "ticket.assign",
        "ticket.close",
        "ticket.create",
        "ticket.delete",
        ...
    ]
}
```

Example Response:
```JSON
{
    "updated": true,
    "role_id": 8
}
```
---
### Delete Role
`DELETE /api/http.php/role.delete.json`

Params:

role_id: Id of role to delete.(required)\

Example Request Body:
```JSON
{
    "role_id": 8
}
```

Example Response:
```JSON
{
    "deleted": true,
    "role_id": 8
}
```