# Relevant Implications

For this project I chose the implication of `Future proofing` and `Privacy`

I chose this because my Web App is written 2 programming languages that are used a lot in newer projects, for example, my Dhruv Banking API is written in JS with the Express.js framework, Express is very popular and is used a lot in high level API's because of it's developer experiance and how easy it is to write. I also wrote the Dhruv Banking website in Python, with the flask framework.

Evidence of relevent implications also is my strong OOP code, with classes, and polymorphism for the custom errors and user classes.

e.g, when making tokens, I store the user class in a user object, with can be used asynchronously to make multiple instances of the class:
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

router.post("/", async (req, res) => {
  // Querying the database
  const query = "SELECT * FROM users WHERE username=$1";
  const values = [req.body.name];

  // Here we are querying the database to get the use data
  pool.query(query, values, async (err, sqlRes) => {
    if (err) {
      return res.status(500).send({ detail: err.stack });
    } else if (sqlRes.rowCount === 0) {
      return res.status(500).send({ detail: "User does not exist." });
    }

    const sql = sqlRes.rows[0];

    // OOP
    let user = new UserToken(sql.username, sql.role, sql.password); // HERE I AM MAKING A CLASS WHICH CAN THEN CALL A CLASS METHOD TO RETURN THE DATA IN JSON FORM

    // If the hashed password, and the password requested are the same, then we return true
    if (!(await bcrypt.compare(req.body.password, user.password))) {
      return res.status(400).send({ detail: "Incorrect password" });
    }

    // Generate the access token
    const accessToken = generateAccessToken(user.returnObject); 

    console.log("created user with token: " + user.role)
    // Then we send back the access token.
    res.send({ accessToken: accessToken });
  });
});

```

## User Flagging

I have also implements a User Logging feature which only allows 1 user from one computer to make a account, as the remote address is logged in a database

```js
function flagIpAddress(req, res, next) {
  const ip = req.ip;
  const query = "SELECT * FROM flagged_ips WHERE ip=$1";
  const values = [ip];

  // check to see if the ip exists.
  pool.query(query, values, (err, sqlres) => {
    if (err) {
      res.status(500);
      return res.send({ detail: "Internal Server Error" });
    } else if (sqlres.rowCount === 0) {
      // else if they don't exist, then we just add them
      const addUserQuery = "INSERT INTO flagged_ips (ip) VALUES ($1)";
      const addUserValues = values;
      pool.query(addUserQuery, addUserValues, (error, sqlResTwo) => {
        if (error) {
          res.staus(500);
          return res.send({ detail: "Internal Server Error" });
        } else {
          next();
        }
      });
    } else {
      // IF they are god, then we let them make the account
      const authHeader = req.headers["authorization"];
      const token = authHeader && authHeader.split(" ")[1]; // Splitting because it goes: "Bearer [space] TOKEN"
      let decoded = jwt.verify(token, process.env.ACCESS_TOKEN_SECRET);

      let role = decoded.role;

      if (role === roleData.god || role === roleData.admin) {
        next();
      } else {
        res.status(400);
        return res.send({
          detail: "You already exist, please use your previous account",
        });
      }
    }
  });
}

```

## Role based authentication 

We have 7 roles in total

```js
const roles = {
  dhruv: "DHRUV",
  god: "GOD",
  admin: "ADMIN",
  basic: "BASIC",
  reset: "RESET",
  verifyEmail: "VERIFY",
};
```

These roles are used in different ways, the Dhruv Role can do anything, the god role can do anything except used the special dhruv endpoint, the admin role can not udate a user, or send money from another users account. Basic is for normal users, Reset is used in the reset password token, and verify is used in the authentication of a user email to create their account.

## Modal

This API runs on a 0 trust model, which just means that everything is verified, from tokens, to usernames, and also to passwords.