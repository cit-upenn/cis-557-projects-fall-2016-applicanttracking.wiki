* **URL**

  `api/v1/awards/:id.json`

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
    "name": "Academy Awards",
    "description": "for a great film"
}
```

* **Success Response:**
  * **Code:** 200 <br />
  * **Content:** 
```
{
    "id": 3,
    "name": "Academy Award",
    "description": "for a great film",
    "date": "2016-11-06",
    "user_id": 2,
    "created_at": "2016-11-15T22:43:32.514Z",
    "updated_at": "2016-11-15T22:43:32.514Z",
    "url": "http://localhost:3000/awards/3.json"
}
```

* **Error Response:**

  * **Code:** 400 <br />
    **Content:**
```
{
    errors: {
        "date": ["can't be blank"]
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

  `curl -XPUT -H 'Content-Type: application/json' -H 'access-token: Oj213oDL5VZrili9kZz21g' -H 'client: 86KT-1rrcsusyUEJj7KdBQ' -H "uid: john@email.com" -H 'Token-Type: Bearer' -d '{"name":"Academy Award","description":"for a great film"}' 'https://young-waters-82488.herokuapp.com/api/v1/awards/1.json'`