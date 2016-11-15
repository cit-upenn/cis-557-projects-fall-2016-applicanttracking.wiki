* **URL**

  `/awards/:id.json`

* **Method:**
  `PATCH/PUT`
  
* **Data Params:**

  * **Request header:** `{"Content-Type" => 'application/json'}`
  * **Request content:**
```
{
    "name": "Academy Awards",
    "description": "for a great film"
}
```

* **Success Response:**
  * **Code:** 200 <br />
  * **Content:** 
```
{
    "id": 1,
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
    "created_at": "2016-11-06T20:08:45.758Z",
    "updated_at": "2016-11-14T02:01:21.106Z",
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

  `curl -XPUT -H 'Content-Type: application/json' -d '{"first_name":"james","last_name":"lee"}' 'http://cis557-chenjr95.c9users.io:8080/awards/1.json'`