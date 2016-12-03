* **URL**

  `/api/v1/auth/admin`

* **Method:**
  `POST`
  
* **Data Params:**

  * **Request header:** `{"Content-Type" => 'application/json'}`
  * **Request content:**
```
{
    "email":"admin@email.com",
    "password":"123456", 
    "password_confirmation":"123456"
}
```

* **Success Response:**
  * **Code:** 200 <br />
  * **Relevant Headers:**

    * **Access-Token:** EukpweEEOnDryCoxf9Db1w
    * **Token-Type:** Bearer
    * **Client:** mgS2Vx7G8BjxjZioLA_I9w
    * **Expiry:** 1481941179
    * **Uid:** john@email.com

  * **Content:** 
```
{
    "status":"success",
    "data":{
              "id":1,
              "email":"admin@email.com",
              "created_at":"2016-12-03T02:19:38.938Z",
              "updated_at":"2016-12-03T02:19:39.040Z",
              "provider":"email",
              "uid":"admin@email.com"
           }
}
```

* **Error Response:**
  
  * **Code:** 422 (Email already in use) <br />
    **Content:** 
```
{
    "status":"error",
    "data": {
              "id":null,
              "email":"admin@email.com",
              "created_at":null,
              "updated_at":null,
              "provider":"email",
              "uid":""
             },
    "errors":{
               "email":["already in use"],
                "full_messages":["Email already in use"]
             }
}
```

  * **Code:** 422 (Password too short) <br />
    **Content:** 
```
{
    "status":"error",
    "data": {
              "id":null,
              "email":"admin@email.com",
              "created_at":null,
              "updated_at":null,
              "provider":"email",
              "uid":""
             },
    "errors":{
               "password":["is too short (minimum is 6 characters)"],
               "full_messages":["Password is too short (minimum is 6 characters)"]
             }
}
```

* **Sample Call:**

  `curl -v -XPOST -H 'Content-Type: application/json' -d '{ "email":"admin@email.com", "password":"123456", "password_confirmation":"123456"}' 'https://young-waters-82488.herokuapp.com/api/v1/auth/admin'`