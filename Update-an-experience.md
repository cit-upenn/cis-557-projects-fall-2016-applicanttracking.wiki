* **URL**

  `/experiences/:id.json`

* **Method:**
  `PATCH/PUT`
  
* **Data Params:**

  * **Request header:** `{"Content-Type" => 'application/json'}`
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

* **Sample Call:**

  `curl -XPUT -H 'Content-Type: application/json' -d '{"company": "Microsoft"}' 'http://cis557-chenjr95.c9users.io:8080/experiences/1.json'`