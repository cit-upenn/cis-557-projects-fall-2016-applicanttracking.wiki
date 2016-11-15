* **URL**

  `/experiences/user/:id.json`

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
    "start": "2016-11-15",
    "end_date": "2016-11-15",
    "current": true,
    "title": "asdf",
    "company": "asdf",
    "description": "asdf",
    "user_id": 2,
    "created_at": "2016-11-15T22:36:53.804Z",
    "updated_at": "2016-11-15T22:36:53.804Z",
    "url": "http://localhost:3000/experiences/1.json"
}, {
    "id": 2,
    "start": "2016-11-15",
    "end_date": "2016-11-15",
    "current": true,
    "title": "Software Engineering Intern",
    "company": "Apple",
    "description": "working on software stuff",
    "user_id": 2,
    "created_at": "2016-11-15T23:44:55.803Z",
    "updated_at": "2016-11-15T23:44:55.803Z",
    "url": "http://localhost:3000/experiences/2.json"
}]
```

* **Sample Call:**

  `curl -H 'Content-Type: application/json' 'http://cis557-chenjr95.c9users.io:8080/experiences/user/2.json'`