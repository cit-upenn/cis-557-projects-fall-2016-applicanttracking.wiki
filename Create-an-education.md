* **URL**

  `/educations.json`

* **Method:**
  `POST`
  
* **Data Params:**

  * **Request header:** `{"Content-Type" => 'application/json'}`
  * **Request content:**
```
{
    "start": "2016-11-15",
    "end_date": "2016-11-15",
    "current": true,
    "degree": "asdf",
    "school": "asdf",
    "gpa": 1.12,
    "major": "asdf",
    "minor": "asdf",
    "user_id": 2,
}
```

* **Success Response:**
  * **Code:** 201 <br />
  * **Content:** 
```
{
    "id": 2,
    "start": "2016-11-15",
    "end_date": "2016-11-15",
    "current": true,
    "degree": "asdf",
    "school": "asdf",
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
        "start": ["can't be blank"]
    }
}
```

* **Sample Call:**

  `curl -XPOST -H 'Content-Type: application/json' -d '{"start": "2016-11-15", "end_date": "2016-11-15", "current": true, "degree": "asdf", "school": "asdf", "gpa": 1.12, "major": "asdf", "minor": "asdf", "user_id": 2, }' 'http://cis557-chenjr95.c9users.io:8080/educations.json'`