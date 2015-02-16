### Create user

`POST /users`

Creates a new user

**Request**

Headers

* `Content-Type: application/json`

```
{name: "Bob Dylan", 
username: "bobby", 
password: "password", 
email: "bobby@example.com"}
```

**Response**

```
201 Created

**Body**
{id: 1, 
name: "Bob Dylan", 
username: "bobby", 
email: "bobby@example.com", 
token: "920183(===1121"}
```
