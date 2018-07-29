Welcome to the agora wiki!

# Authentication
Required for all `GET` routes

# /apps

`GET /apps`
Request: Requires JWT

`GET /apps/:username`
Request: Requires JWT

`POST /apps'
```
{
  "first_name": "string",
  "last_name": "string",
  "username": "string, unique",
  "email": "string",
  "response": "string"
}
```