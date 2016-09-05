This is for the Token endpoint. Define the URL with this global variable:

```
var foodloop_token_url = ...
```

This endpoint is then called with the following post data:

```
{
  "token": "mytokenvalue"
}
```

On a success this expects a response of:

```
{
  "success": true,
  "username": "usernametouse"
}
```

On a failure this expects a response of:

```
{
  "success": false,
  "message": 'Token is invalid or has already been used'
}
```