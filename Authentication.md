# Token Authentication

## TOKEN Endpoint `/users/login`

This endpoint is to get a token for all other endpoints. 

Here is an example of a user that already exists, and to get a toke make a request with JSON and this format:

```json
{
    "name": "Rick__Astley",
    "password": "ILoveRickAstleyNoHomo"
}
```

and the data that is stored is in json form, which stores the user object:

```js
// User class
class UserToken {
  constructor(name, role, password) {
    this.name = name;
    this.role = role;
    this.password = password;
  }

  get returnObject() {
    return {
      name: this.name,
      role: this.role,
      password: this.password,
    };
  }
}
```

as you can see, the token stores the username, role, as well as the password but hashed (Blowfish unix hash 12 rounds) so there is a 0 trust solution within this API

Here is an example of what the token holds:

```json
{
  "name": "Rick__Astley",
  "role": "BASIC",
  "password": "$2b$12$Sqp6QCwo68OdVbs/i22J4OCjJCNczfx9MC6oBLJGWC9joKcLg/ch.",
  "iat": 1665996566,
  "exp": 1666082966
}
```

## If the username is incorrect

Is the username is incorrect, the endpoint returns an error:

```json
{
    "detail": "User does not exist."
}
```

## If the password is incorrect

Is the password is incorrect, the endpoint returns an error

```json
{
    "detail": "Incorrect password"
}
```