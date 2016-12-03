* **URL**

  `api/v1/users.json`

* **Method:**
  `GET`
  
* **Data Params:**

  * Request header: 
     * `{"Content-Type" => 'application/json'}`
     * `{"Access-Token" => Oj213oDL5VZrili9kZz21g}`
     * `{"Client" => 86KT-1rrcsusyUEJj7KdBQ}`
     * `{"Uid" => john@email.com}`
     * `{"Token-Type" => Bearer}`

* **Success Response:**
  * **Code:** 200 <br />
  * **Content:** 
```
[{
    "id": 1,
    "first_name": "JOhn",
    "middle_name": "Smith",
    "last_name": "James",
    "dob": null,
    "phone": 12354367582,
    "email": "something@gmail.com",
    "street_address": "123 sesame st",
    "city": "sunnyvale",
    "state": "California",
    "country": "USA",
    "zipcode": "12345",
    "submitted": null,
    "created_at": "2016-11-06T20:08:45.758Z",
    "updated_at": "2016-11-06T20:08:45.758Z",
    "url": "http://cis557-chenjr95.c9users.io:8080/users/1.json"
}, {
    "id": 2,
    "first_name": "Mickey ",
    "middle_name": "N/A",
    "last_name": "Mouse",
    "dob": null,
    "phone": 123,
    "email": "mickey@gmail.com",
    "street_address": "999 Adventure Street",
    "city": "Orlando",
    "state": "Florida",
    "country": "USA",
    "zipcode": "11111",
    "submitted": null,
    "created_at": "2016-11-06T20:21:24.229Z",
    "updated_at": "2016-11-06T20:21:24.229Z",
    "url": "http://cis557-chenjr95.c9users.io:8080/users/2.json"
}]
```

   * **Code:** 401 <br />
     **Content:** 
```
{
    errors: {
        ["Authorized users only."]
    }
}
```


* **Sample Call:**

  `curl -H 'Content-Type: application/json' -H 'access-token: Oj213oDL5VZrili9kZz21g' -H 'client: 86KT-1rrcsusyUEJj7KdBQ' -H "uid: john@email.com" -H 'Token-Type: Bearer' 'https://young-waters-82488.herokuapp.com/api/v1/users.json'`