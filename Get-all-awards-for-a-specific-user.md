* **URL**

  `/awards/user/:id.json`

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
    "name": "Academy Award",
    "description": "for a great film",
    "date": "2016-11-06",
    "user_id": 2,
    "created_at": "2016-11-06T20:35:39.354Z",
    "updated_at": "2016-11-15T22:51:25.801Z",
    "url": "http://localhost:3000/awards/1.json"
}, {
    "id": 2,
    "name": "something",
    "description": "again",
    "date": "2016-11-11",
    "user_id": 2,
    "created_at": "2016-11-15T22:28:38.035Z",
    "updated_at": "2016-11-15T22:28:38.035Z",
    "url": "http://localhost:3000/awards/2.json"
}]
```

* **Sample Call:**

  `curl -H 'Content-Type: application/json' 'http://cis557-chenjr95.c9users.io:8080/awards/user/2.json'`