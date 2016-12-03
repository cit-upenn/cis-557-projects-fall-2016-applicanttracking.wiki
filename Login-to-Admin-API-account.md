* **URL**

  `/api/v1/auth/admin/sign_in/`

* **Method:**
  `POST`
  
* **Data Params:**

  * **Request header:** `{"Content-Type" => 'application/json'}`
  * **Request content:**
```
{
    "email":"admin@email.com", 
    "password":"123456" 
}
```

* **Success Response:**
  * **Code:** 200 <br />
  * **Relevant Headers:**

    * **Access-Token:** EukpweEEOnDryCoxf9Db1w
    * **Token-Type:** Bearer
    * **Client:** mgS2Vx7G8BjxjZioLA_I9w
    * **Expiry:** 1481941179
    * **Uid:** admin@email.com

  * **Content:** 
```
{
    "status":"success",
    "data":{
              "id":2,
              "email":"admin@email.com",
              "provider":"email",
              "uid":"admin@email.com"
            }
}
```

* **Error Response:**
  
  * **Code:** 401 <br />
    **Content:** 
```
{
    "errors":["Invalid login credentials. Please try again."]
}
```

* **Sample Call:**

  `curl -v -XPOST -H 'Content-Type: application/json' -d '{"email":"admin@email.com", "password":"123456"}' 'https://young-waters-82488.herokuapp.com/api/v1/auth/admin/sign_in'`