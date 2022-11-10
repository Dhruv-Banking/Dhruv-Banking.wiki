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

## POST -/ Post users && Authentication 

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

<hr />

## DELETE -/ Delete Users 

### Login a user  `/deleteUser?username={USERNAME}`

This is the endpoint to delete a user from the database

Here is a request body example:

```json
{
    "password": "e"
}
```

and it requires the token to have the same username as the person you are trying to delete, which makes it even more secure.

You can get a range of errors, from the password being incorrect, and to the user not even existing

example request:

```
curl --location --request DELETE 'https://dhruv-banking.vercel.app/deleteUser?username=kjh' \
--header 'Authorization: Bearer <INSERT TOKEN>' \
--header 'Content-Type: application/json' \
--data-raw '{
    "password": "{PASSWORD}"
}'
```

<hr />

## PUT -/ Transfer Money && Update users 

### Transfer Money  `/checkingsToSavings?username={USERNAME}` && `savingsToCheckings?username={USERNAME}`

This endpoint is to transfer money, but they are both relatively the same, so both the endpoints have the same request body, but they just do the inverse of eachother

Example request body:

```
{
    "amount": 0,
    "password": "{PASSWORD FOR USER}"
}
```

the request body takes 2 parameters, the amount (Has to be in int, or else error) and the password for the user sending money

You can also get a range of errors here, incorrect password, insufficient funds, trying to send negative money and so on.

example requests:
```
curl --location --request PUT 'https://dhruv-banking.vercel.app/{checkingsToSavings OR savingsToChekcings}?username=dRayat' \
--header 'Authorization: Bearer <INSERT TOKEN>' \
--header 'Content-Type: application/json' \
--data-raw '{
    "amount": 0,
    "password": "{PASSWORD}"
}'
```

<br />

### Transfer Money to Another User  `/transferToAnotherUser?userFrom={USERNAME}`

This endpoint is to send money from one user to another, it takes the userfrom as a request query, and the rest of the values in the request body

Example request body:
```
{
    "userTo": "Rick__Astley",
    "amount": 69420,
    "password": "OMGAstleySoHotNoHomo"
}
```

Here you can also get errors, such as insufficient funds, the sender does not exist, or the receiver does not exist

example request:

```
curl --location --request PUT 'https://dhruv-banking.vercel.app/transferToAnotherUser?userFrom=dRayat' \
--header 'Authorization: Bearer <INSERT TOKEN>' \
--header 'Content-Type: application/json' \
--data-raw '{
    "userTo": "Rick__Astley",
    "amount": 96420,
    "password": "OMGAstleySoHotNoHomo"
}'
```

<br />

### Update user `/updateUser?username={USERNAME}`

This endpoint is to update users from the database, e.g username, name, email etc.

item ranges from username, firstname, lastname, email, and password

Example request body:

```
{
    "changeRecord": "{ITEM}",
    "changeTo": "{change record to}"
}
```

if the item is empty you get an error, and so on

example request:

```
curl --location --request PUT 'https://dhruv-banking.vercel.app/updateUser?username=dRayat' \
--header 'Authorization: Bearer <INSERT TOKEN>' \
--header 'Content-Type: application/json' \
--data-raw '{
    "changeRecord": "{ITEM}",
    "changeTo": "{CHANGE TO}"
}'
```

<br />

### Reset password Email `/updateUser?username={USERNAME}`

This is the endpoint to reset a users email, it sends an email to their current email with a reset link as well as a token with the role of `RESET` :exploding_head: I know, so secure, it does not have a request body rather it has a username query parameter and gets their email, and sends an email to them

Example request:
```
curl --location --request PUT 'https://dhruv-banking.vercel.app/resetPasswordEmail?username=dRayat'
```

<br />

### Reset password `/resetPassword`

This endpoint a token with the username of the user who send the reset request, and does take a request body with the newPassword

Example request body:

```json
{
    "newPassword": "HowIsRickAstleySoHotNoHomo"
}
```

example request:
```
curl --location --request PUT 'https://dhruv-banking.vercel.app/resetPassword' \
--header 'Authorization: Bearer <INSERT TOKEN>' \
--header 'Content-Type: application/json' \
--data-raw '{
    "newPassword": "HowIsRickAstleySoHotNoHomo"
}'
```