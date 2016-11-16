* **URL**

  `/extracurriculars/:id.json`

* **Method:**
  `PATCH/PUT`
  
* **Data Params:**

  * **Request header:** `{"Content-Type" => 'application/json'}`
  * **Request content:**
```
{
    "organization": "Chess Club"
}
```

* **Success Response:**
  * **Code:** 200 <br />
  * **Content:** 
```
{
    "id": 2,
    "start": "2016-11-14",
    "end_date": "2016-11-15",
    "organization": "Chess Club",
    "current": false,
    "position": "Coach",
    "description": "I coach soccer",
    "user_id": 2,
    "created_at": "2016-11-16T01:08:06.020Z",
    "updated_at": "2016-11-16T01:08:06.020Z",
    "url": "http://localhost:3000/extracurriculars/2.json"
}
```

* **Error Response:**

  * **Code:** 400 <br />
    **Content:**
```
{
    errors: {
        "position": ["can't be blank"]
    }
}
```

* **Sample Call:**

  `curl -XPUT -H 'Content-Type: application/json' -d '{"organization": "Chess Club"}' 'http://cis557-chenjr95.c9users.io:8080/extracurriculars/1.json'`