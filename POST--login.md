### Login

`POST /login`

Login the given user

**Request**

Headers

* `Content-Type: application/json`

```
{username: "bobby", 
password:  "password"}
```

**Response**

**Success**
```
201 CREATED

{token: "12o3891p23nda==1299318"}
```

**Failure**

```
401 UNAUTHORIZED

{"error": "Invalid username or password"}
```