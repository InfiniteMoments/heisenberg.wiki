### Create user

`POST /users`

Creates a new user

**Request**

```json
Method:
>> POST

Headers:
>> Content-Type: application/json
>> Accept: application/json

Body:
{
    "name": "Bob Dylan", 
    "username": "bobby", 
    "password": "password", 
    "email": "bobby@example.com"
}
```

**Response**

**Success**

```json
Headers:
>> Status: 201

Body:
{
    "id": 1, 
    "name": "Bob Dylan", 
    "username": "bobby", 
    "email": "bobby@example.com", 
    "token": "920183(===1121"
}
```

**Failure**
```json
Headers:
>> Status: 422

Body:
{
    "errors": {
        "name": [
            "can't be blank"
        ],
        "username": [
            "can't be blank",
            "is invalid"
        ],
        "email": [
            "has already been taken"
        ],
        "password": [
            "is too short (minimum is 6 characters)"
        ]
    }
}
```