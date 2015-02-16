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