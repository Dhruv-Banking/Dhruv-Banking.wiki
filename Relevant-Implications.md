# Relevant Implications

For this project I chose the implication of Future proofing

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