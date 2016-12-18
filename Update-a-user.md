* **URL**

  `api/v1/users/:id.json`

* **Method:**
  `PATCH/PUT`
  
* **Data Params:**

  * **Request header:** 
     * `{"Content-Type" => 'application/json'}`
     * `{"Access-Token" => Oj213oDL5VZrili9kZz21g}`
     * `{"Client" => 86KT-1rrcsusyUEJj7KdBQ}`
     * `{"Uid" => john@email.com}`
     * `{"Token-Type" => Bearer}`

  * **Request content:**
```
{
    "first_name": "john",
    "last_name": "smith"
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
    "submitted": false,
    "user_credential_id": null,
    "travel_score": "0",
    "sport_score": 0.0,
    "personal_projects_score": 0.0,
    "voluntary_score": 0.0,
    "achievements_score": 0.0,
    "passion_score": 0.0,
    "study_score": 0.0,
    "work_score": 0.0,
    "self_reflection_score": 0.0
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

  `curl -XPUT -H 'Content-Type: application/json' -H 'access-token: Oj213oDL5VZrili9kZz21g' -H 'client: 86KT-1rrcsusyUEJj7KdBQ' -H "uid: john@email.com" -H 'Token-Type: Bearer' -d '{"first_name":"james","last_name":"lee"}' 'https://young-waters-82488.herokuapp.com/api/v1/users/1.json'`