# Endpoints

These are all the endpoints for the API

> Please note, all requests will be showed in CURL

## GET -/ Get users

### Root URL `/`

This endpoint is to check if your token is working properly, if the token you were given is correct you will get this response:

```json
{
    "detail": "Please pick an endpoint, refer to the docs"
}
```

but if the token is incorrect, you will get this response back:

```json
{
    "result": "Forbidden"
}
```

example request:

```
curl --location --request GET 'https://dhruv-banking.vercel.app/' \
--header 'Authorization: Bearer <INSERT TOKEN>'
```