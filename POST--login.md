### Login

`POST /login`

Login the given user

**Request**
```json
Method:
>> POST

Headers:
>> Content-Type: application/json
>> Accept: application/json

Body:
{
    "username": "bobby", 
    "password":  "password"
}
```

**Response**

**Success**
```json
Headers:
>> Status:  201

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
>> Status:  401

Body:
{
    "error": "Invalid username or password"
}
```