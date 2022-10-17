# Welcome to the Dhruv Banking API

This API is NOT TRANSFERRING real money, rather just some random ints; this API is for an Assessment, it is only proof of concept that banks are easy to make.

## Info

This is an REST api that performs CRUD (Create, Read, Update, and Delete) operations on a Postgre sql database hosted on the BEST sql host: Elephant SQL.

It was coded in JS with the Node JS framework, and the API was created using Express.js one of the best API libraries. 

It has Token authentication with JWT (JSON Web Tokens), Rate limiting, Cors so it can be used on a JS Front-End and a IP logger so no more than one account is able to be created from one IP, user verification, and a nice Object Oriented feel when making changes.

## User Class

The base user class is a JS class using the spicy new `this` keyword:

```js
class UserClass {
    constructor(uuid, username, firstname, lastname, email, password, role, checkings, savings) {
        this.uuid = uuid;
        this.username = username;
        this.firstname = firstname;
        this.lastname = lastname;
        this.email = email;
        this.password = password;
        this.role = role;
        this.checkings = checkings;
        this.savings = savings;
    }

    get returnJson() {
        return {
            uuid: this.uuid,
            username: this.username,
            firstname: this.firstname,
            lastname: this.lastname,
            email: this.email,
            password: this.password,
            role: this.role,
            checkings: this.checkings,
            savings: this.savings
        }
    }
}
```
as you can see, there is a `constructor` method which we can use to actually make an obj with values, and another function which returns the data as a nice readable JSON

## Base URL
https://dhruv-banking.vercel.app/

other API endpoints will follow the format of {base_url}/{endpoint}