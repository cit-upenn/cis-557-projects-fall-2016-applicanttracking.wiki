* **URL**

  `/users.json`

* **Method:**
  `POST`
  
* **Data Params:**

  * **Request header:** `{"Content-Type" => 'application/json'}`
  * **Request content:**
```
{
    "first_name": "james",
    "middle_name": "Smith",
    "last_name": "lee",
    "dob": "2016-11-14",
    "phone": 12354367582,
    "email": "something@gmail.com",
    "street_address": "123 sesame st",
    "city": "sunnyvale",
    "state": "California",
    "country": "USA",
    "zipcode": "12345",
    "submitted": false
}
```

* **Success Response:**
  * **Code:** 201 <br />
  * **Content:** 
```
{
    "id": 3,
    "first_name": "james",
    "middle_name": "Smith",
    "last_name": "lee",
    "dob": "2016-11-14",
    "phone": 12354367582,
    "email": "something@gmail.com",
    "street_address": "123 sesame st",
    "city": "sunnyvale",
    "state": "California",
    "country": "USA",
    "zipcode": "12345",
    "created_at": "2016-11-14T03:03:45.071Z",
    "updated_at": "2016-11-14T03:03:45.071Z",
    "submitted": false
}
```

* **Error Response:**

  * **Code:** 400 <br />
    **Content:** 
```
{
    errors: {
        "dob": ["can't be blank"]
    }
}
```

* **Sample Call:**

  `curl -XPOST -H 'Content-Type: application/json' -d '{"first_name": "james", "middle_name": "Smith", "last_name": "lee", "dob": "2016-11-14", "phone": 12354367582, "email": "something@gmail.com", "street_address": "123 sesame st", "city": "sunnyvale", "state": "California", "country": "USA", "zipcode": "12345", "submitted": false}' 'http://cis557-chenjr95.c9users.io:8080/users.json'`