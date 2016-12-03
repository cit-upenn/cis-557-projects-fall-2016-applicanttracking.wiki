* **URL**

  `api/v1/educations/:id.json`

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
    "id": 4,
    "start": "2016-11-15",
    "end_date": "2016-11-15",
    "current": true,
    "degree": "Bachelors",
    "school": "University of Pennsylvania",
    "gpa": 3.12,
    "major": "Computer Science",
    "minor": "N/A",
    "user_id": 2,
    "created_at": "2016-11-15T23:16:35.869Z",
    "updated_at": "2016-11-15T23:16:35.869Z",
    "url": "http://localhost:3000/educations/4.json"
}
```

* **Error Response:**

  * **Code:** 400 <br />
    **Content:** `{"errors":"Education doesn't exist"}`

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

  `curl -H 'Content-Type: application/json' -H 'access-token: Oj213oDL5VZrili9kZz21g' -H 'client: 86KT-1rrcsusyUEJj7KdBQ' -H "uid: john@email.com" -H 'Token-Type: Bearer' 'https://young-waters-82488.herokuapp.com/api/v1/educations/1.json'`