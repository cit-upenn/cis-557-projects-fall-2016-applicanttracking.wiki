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
    "degree": "Bachelor's",
    "school": "University of Pennsylvania",
    "gpa": 3.12,
    "major": "Computer Science",
    "minor": "N/A",
    "user_id": 2
}
```

* **Success Response:**
  * **Code:** 201 <br />
  * **Content:** 
```
{
    "id": 3,
    "start": "2016-11-15",
    "end_date": "2016-11-15",
    "current": true,
    "degree": "Bachelor's",
    "school": "University of Pennsylvania",
    "gpa": 3.12,
    "major": "Computer Science",
    "minor": "N/A",
    "user_id": 2
    "created_at": "2016-11-15T23:02:43.297Z",
    "updated_at": "2016-11-15T23:02:43.297Z",
    "url": "http://localhost:3000/educations/3.json"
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

  `curl -XPOST -H 'Content-Type: application/json' -d '{ "start": "2016-11-15", "end_date": "2016-11-15", "current": true, "degree": "Bachelor's", "school": "University of Pennsylvania", "gpa": 3.12, "major": "Computer Science", "minor": "N/A", "user_id": 2}' 'http://cis557-chenjr95.c9users.io:8080/educations.json'`