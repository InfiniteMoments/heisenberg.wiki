### Update user

`PUT /users/:id`

Updates the given user details

**Request**

Headers

* `Content-Type: application/json`
* `Authorization: Bearer <token>`

```
{name: "Bob Dylan Jr.", 
password: "new_password" [optional], 
email: "bobby@example.com"}
```

**Response**

```
200 OK

{id: 1, 
name: "Bob Dylan Jr.", 
username: "bobby", 
email: "bobby@example.com"}
```
