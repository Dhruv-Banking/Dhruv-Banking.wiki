# Endpoints

These are all the endpoints for the API

> Please note, all requests will be showed in cURL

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

<br />

### Get All Users `/getAllUsers`

This endpoint is to get all the users from the database, if the token is Right, and you have the role `ADMIN`, `DHRUV`, or `GOD`

```json
[
    {
        "uuid": "ec1d7734-cdd7-4f5f-b42d-e6a1a4ae05f4",
        "username": "Rick__Astley",
        "firstname": "Rick",
        "lastname": "Astley",
        "email": "RickAstley@rickastley.rick",
        "password": "$2b$12$Sqp6QCwo68OdVbs/i22J4OCjJCNczfx9MC6oBLJGWC9joKcLg/ch.",
        "savings": 0,
        "checkings": 0,
        "role": "BASIC"
    },
    ...
]
```

If you don't have the right role, you will get this response:

```json
{
    "detail": "You don't have the right role"
}
```

example request:

```
curl --location --request GET 'https://dhruv-banking.vercel.app/getAllUsers' \
--header 'Authorization: Bearer <INSERT TOKEN>'
```

<br />

### Get Specific User `/specificUser?username={username}`

Since no 2 users can have the same name, this is a very efficent way of getting the user data

If the role is not `DHRUV`, `GOD`, `ADMIN`, or `BASIC`, then you will get the error of: 
```
{ 
    detail: "You don't have the right role" 
}
```

and if the `BASIC` role of the token does not match the username you are trying to access, then it will also return an error

Here is the result from the request if a successful request has been made

```json
[
    {
        "uuid": "ec1d7734-cdd7-4f5f-b42d-e6a1a4ae05f4",
        "username": "Rick__Astley",
        "firstname": "Rick",
        "lastname": "Astley",
        "email": "RickAstley@rickastley.rick",
        "savings": 0,
        "checkings": 0,
        "role": "BASIC"
    }
]
```

example request:

```
curl --location --request GET 'https://dhruv-banking.vercel.app/specificUser?username={USERNAME}' \
--header 'Authorization: Bearer <INSERT TOKEN>'
```

<hr />

## POST -/ Delete user

### Login a user  `/authUserLogin`

This endpoint is to auth a user login, it takes a username and a password in the request body as JSON format

If the username does not exist you will get this error:

```json
{
    "detail": "User does not exist."
}
```

If the password is incorrect, you will get this error:

```json
{
    "detail": "Failure"
}
```

example request:

```
curl --location --request POST 'https://dhruv-banking.vercel.app/authUserLogin' \
--header 'Authorization: Bearer <INSERT TOKEN>' \
--header 'Content-Type: application/json' \
--data-raw '{
    "username": "{USERNAME}",
    "password": "{PASSWORD}"
}'
```

<br />

### Create users `/authUserLogin`

This endpoint is to send a verification email to a user who just signed up, with a token which holds all their data and is encrypted :0

Request Body:
```json
{
    "username": "RickAstley",
    "firstname": "Rick",
    "lastname": "Astley",
    "email": "ILoveRickAstley@rick.com",
    "password": "ILoveRickAstleyNoHomo"
}
```

is the email did not send, or does not exist, it will return the error of:
```json
{ 
    detail: "Error sending email. Please try again later." 
}
```

example request:
```
curl --location --request POST 'https://dhruv-banking.vercel.app/verifyUserEmail' \
--header 'Content-Type: application/json' \
--data-raw '{
    "username": "{USERNAME}",
    "firstname": "{FISRTNAME}",
    "lastname": "{LASTNAME}",
    "email": "{EMAIL}",
    "password": "{PASSWORD}"
}'
```

<br />

### Creates a record of User `/postUser`

This endpoint takes the token given from the `/verifyUserEmail` endpoint as the bearer token, and gets the data necessary from that token, and that token as a special role of `VERIFY` so no other tokens can possibly work. gg ez hackers imagine I am too good at code. it has no request body, and just takes the token.

example request:

```
curl --location --request POST 'https://dhruv-banking.vercel.app/postUser' \
--header 'Authorization: Bearer <INSERT TOKEN>'
```