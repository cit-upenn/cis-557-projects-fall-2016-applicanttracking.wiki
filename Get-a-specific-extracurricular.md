* **URL**

  `/extracurriculars/:id.json`

* **Method:**
  `GET`
  
* **Data Params:**

  * Request header: `{"Content-Type" => 'application/json'}`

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

* **Sample Call:**

  `curl -H 'Content-Type: application/json' 'http://cis557-chenjr95.c9users.io:8080/extracurriculars/1.json'`