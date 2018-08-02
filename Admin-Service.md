Welcome to the agora wiki!

# Authentication
Required for all routes

# Type
```
{
  "id": "integer, serial"
  "first_name": "string",
  "last_name": "string",
  "username": "string, unique",
  "email": "string",
  "created_at": "date",
  "updated_at": "date"
}
```

# /admin

`POST /admin`
```
{
  "last_name": "string",
  "first_name": "string",
  "email": "string",
  "username": "string",
  "password": "string"
}
```

`POST /admin/project`
```
{
}
```