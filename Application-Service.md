# Authentication
Required for all `GET` routes

# Type
```
{
  "id": "integer, serial"
  "first_name": "string",
  "last_name": "string",
  "username": "string, unique",
  "email": "string",
  "response": "string",
  "created_at": "date",
  "updated_at": "date"
}
```

# /apps

`GET /apps`

Request: Requires JWT

```
{
  "offset": "number" <defaults to 0>,
  "limit": "number" <defaults to 10>,
  "filter": "string" <defaults to 'any'>
}
```

`GET /apps/:username`

Request: Requires JWT

`POST /apps`

Request:
```
{
  "first_name": "string",
  "last_name": "string",
  "username": "string",
  "email": "string",
  "response": "string"
}
```