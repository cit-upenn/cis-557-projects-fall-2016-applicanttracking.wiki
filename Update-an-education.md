* **URL**

  `/educations/:id.json`

* **Method:**
  `PATCH/PUT`
  
* **Data Params:**

  * **Request header:** `{"Content-Type" => 'application/json'}`
  * **Request content:**
```
{
    "school": "University of Hamberg"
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
    "degree": "asdf",
    "school": "University of Hamberg",
    "gpa": 1.12,
    "major": "asdf",
    "minor": "asdf",
    "user_id": 2,
    "created_at": "2016-11-15T22:35:48.093Z",
    "updated_at": "2016-11-15T22:35:48.093Z",
    "url": "http://localhost:3000/educations/2.json"
}
```

* **Error Response:**

  * **Code:** 400 <br />
    **Content:**
```
{
    errors: {
        "degree": ["can't be blank"]
    }
}
```

* **Sample Call:**

  `curl -XPUT -H 'Content-Type: application/json' -d '{"school": "University of Hamberg"}' 'http://cis557-chenjr95.c9users.io:8080/educations/1.json'`