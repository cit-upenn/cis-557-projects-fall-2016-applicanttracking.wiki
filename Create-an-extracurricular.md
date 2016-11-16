* **URL**

  `/extracurriculars.json`

* **Method:**
  `POST`
  
* **Data Params:**

  * **Request header:** `{"Content-Type" => 'application/json'}`
  * **Request content:**
```
{
    "start": "2016-11-06",
    "end_date": "2016-11-06",
    "organization": "Volunteering Club",
    "current": false,
    "position": "volunteer",
    "description": "to help people",
    "user_id": 2
}
```

* **Success Response:**
  * **Code:** 201 <br />
  * **Content:** 
```
{
    "id": 1,
    "start": "2016-11-06",
    "end_date": "2016-11-06",
    "organization": "Volunteering Club",
    "current": false,
    "position": "volunteer",
    "description": "to help people",
    "user_id": 2,
    "created_at": "2016-11-06T21:44:47.587Z",
    "updated_at": "2016-11-06T21:44:47.587Z"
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

  `curl -XPOST -H 'Content-Type: application/json' -d '{"start": "2016-11-06","end_date": "2016-11-06","organization": "Volunteering Club","current": false,"position": "volunteer","description": "to help people","user_id": 2}' 'http://cis557-chenjr95.c9users.io:8080/extracurriculars.json'`