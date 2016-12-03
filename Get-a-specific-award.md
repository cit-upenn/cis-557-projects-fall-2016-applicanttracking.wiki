* **URL**

  `api/v1/awards/:id.json`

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
{
    "id": 1,
    "name": "something",
    "description": "awesome",
    "date": "2016-11-06",
    "user_id": 2,
    "created_at": "2016-11-06T20:35:39.354Z",
    "updated_at": "2016-11-06T20:35:39.354Z",
    "url": "http://localhost:3000/awards/1.json"
}
```

* **Error Response:**

  * **Code:** 400 <br />
    **Content:** `{"errors":"Award doesn't exist"}`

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

  `curl -H 'Content-Type: application/json' -H 'access-token: Oj213oDL5VZrili9kZz21g' -H 'client: 86KT-1rrcsusyUEJj7KdBQ' -H "uid: john@email.com" -H 'Token-Type: Bearer' 'https://young-waters-82488.herokuapp.com/api/v1/awards/1.json'`