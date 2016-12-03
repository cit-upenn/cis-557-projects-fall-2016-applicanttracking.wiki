* **URL**

  `api/v1/experiences/:id.json`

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
    "company": "Microsoft"
}
```

* **Success Response:**
  * **Code:** 200 <br />
  * **Content:** 
```
{
    "id": 2,
    "start": "2016-11-15",
    "end_date": "2016-11-15",
    "current": true,
    "title": "Software Engineering Intern",
    "company": "Microsoft",
    "description": "working on software stuff",
    "user_id": 2,
    "created_at": "2016-11-15T23:44:55.803Z",
    "updated_at": "2016-11-15T23:44:55.803Z",
    "url": "http://localhost:3000/experiences/2.json"
}
```

* **Error Response:**

  * **Code:** 400 <br />
    **Content:**
```
{
    errors: {
        "title": ["can't be blank"]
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

  `curl -XPUT -H 'Content-Type: application/json' -H 'access-token: Oj213oDL5VZrili9kZz21g' -H 'client: 86KT-1rrcsusyUEJj7KdBQ' -H "uid: john@email.com" -H 'Token-Type: Bearer' -d '{"company": "Microsoft"}' 'https://young-waters-82488.herokuapp.com/api/v1/experiences/1.json'`