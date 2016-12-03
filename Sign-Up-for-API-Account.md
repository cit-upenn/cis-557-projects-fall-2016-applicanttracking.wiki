* **URL**

  `/api/v1/auth/`

* **Method:**
  `POST`
  
* **Data Params:**

  * **Request header:** `{"Content-Type" => 'application/json'}`
  * **Request content:**
```
{
    "email":"john@email.com", 
    "password":"123456", 
    "password_confirmation":"123456"
}
```

* **Success Response:**
  * **Code:** 200 <br />
  * **Headers:**
```
HTTP/1.1 200 OK 
X-Frame-Options: SAMEORIGIN
X-Xss-Protection: 1; mode=block
X-Content-Type-Options: nosniff
Access-Token: EukpweEEOnDryCoxf9Db1w
Token-Type: Bearer
Client: mgS2Vx7G8BjxjZioLA_I9w
Expiry: 1481941179
Uid: ben@email.com
Content-Type: application/json; charset=utf-8
Etag: W/"0737642df9e0ef4a2009da830e71a3f9"
Cache-Control: max-age=0, private, must-revalidate
X-Request-Id: 0fdcdf5a-4b98-4096-a520-d7fab4d86bfc
X-Runtime: 0.308822
Server: WEBrick/1.3.1 (Ruby/2.3.1/2016-04-26)
Date: Sat, 03 Dec 2016 02:19:39 GMT
Content-Length: 181
Connection: Keep-Alive
```
  * **Content:** 
```
{
    "status":"success",
    "data":{
              "id":3,
              "email":"ben@email.com",
              "created_at":"2016-12-03T02:19:38.938Z",
              "updated_at":"2016-12-03T02:19:39.040Z",
              "provider":"email",
              "uid":"ben@email.com"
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
              "email":"john@email.com",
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
              "email":"john@email.com",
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

  `curl -v -XPOST -H 'Content-Type: application/json' -d '{ "email":"john@email.com", "password":"123456", "password_confirmation":"123456"}' 'http://localhost:3000/api/v1/auth/'`