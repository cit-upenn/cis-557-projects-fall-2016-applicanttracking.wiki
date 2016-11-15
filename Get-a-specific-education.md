* **URL**

  `/educations/:id.json`

* **Method:**
  `GET`
  
* **Data Params:**

  * Request header: `{"Content-Type" => 'application/json'}`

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

* **Sample Call:**

  `curl -H 'Content-Type: application/json' 'http://cis557-chenjr95.c9users.io:8080/educations/1.json'`