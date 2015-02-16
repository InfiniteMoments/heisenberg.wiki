### Get user details

`GET /users/:id`

Gets the details of the given user

**Request**
```json
Method:
>> GET

Headers:
>> Content-Type: application/json
>> Accept: application/json
>> Authorization: Bearer <token>
```

**Response**

```json
>> Status:  200

Body:
{
    "id": 1, 
    "name": "Bob Dylan", 
    "username": "bobby" , 
    "email": "bobby@example.com"
}
```

**Note: The email field is skipped if the user is not the logged in user**

