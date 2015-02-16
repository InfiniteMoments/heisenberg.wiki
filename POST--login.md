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
    "token": "12o3891p23nda==1299318"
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