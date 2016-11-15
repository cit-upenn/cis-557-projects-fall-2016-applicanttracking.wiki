* **URL**

  `/educations/user/:id.json`

* **Method:**
  `GET`
  
* **Data Params:**

  * Request header: `{"Content-Type" => 'application/json'}`

* **Success Response:**
  * **Code:** 200 <br />
  * **Content:** 
```
[{
    "id": 1,
    "start": "2016-11-06",
    "end_date": null,
    "current": true,
    "degree": "Bachelors",
    "school": "University of Pennsylvania",
    "gpa": 3.7,
    "major": "Computer Science",
    "minor": "",
    "user_id": 2,
    "created_at": "2016-11-06T20:50:21.809Z",
    "updated_at": "2016-11-06T20:50:21.809Z",
    "url": "http://localhost:3000/educations/1.json"
}, {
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
}]
```

* **Sample Call:**

  `curl -H 'Content-Type: application/json' 'http://cis557-chenjr95.c9users.io:8080/educations/user/2.json'`