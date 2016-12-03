* **URL**

  `api/v1/extracurriculars/:id.json`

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
    "start": "2016-11-06",
    "end_date": "2016-11-06",
    "organization": "Volunteering Club",
    "current": false,
    "position": "Volunteer;",
    "description": "to do good",
    "user_id": 2,
    "created_at": "2016-11-06T21:44:47.587Z",
    "updated_at": "2016-11-06T21:44:47.587Z",
    "url": "http://localhost:3000/extracurriculars/1.json"
}
```

* **Error Response:**

  * **Code:** 400 <br />
    **Content:** `{"errors":"Extracurricular doesn't exist"}`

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

  `curl -H 'Content-Type: application/json' -H 'access-token: Oj213oDL5VZrili9kZz21g' -H 'client: 86KT-1rrcsusyUEJj7KdBQ' -H "uid: john@email.com" -H 'Token-Type: Bearer' 'https://young-waters-82488.herokuapp.com/api/v1/extracurriculars/1.json'`