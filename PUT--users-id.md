### Update user

`PUT /users/:id`

Updates the given user details

**Request**

```json
Method:
>> PUT

Headers:
>> Content-Type: application/json
>> Accept: application/json
>> Authorization: Bearer <token>

Body:
{
    "name": "Bob Dylan Jr.", 
    "password": "new_password", 
    "email": "bobby@example.com"
}
```

**Note: password field is optional, send it only when user changes their password**

**Response**

**Success**

```json
Headers:
>> Status:  200

Body:
{
    "id": 1, 
    "name": "Bob Dylan Jr.", 
    "username": "bobby", 
    "email": "bobby@example.com"
}
```

**Failure**
```json
Headers:
>> Status:  422

Body:
{
    "errors": {
        "name": [
            "can't be blank"
        ],
        "email": [
            "has already been taken"
        ],
        "password": [
            "is too short (minimum is 6 characters)"
        ]
    }
}