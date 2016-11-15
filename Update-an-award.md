* **URL**

  `/awards/:id.json`

* **Method:**
  `PATCH/PUT`
  
* **Data Params:**

  * **Request header:** `{"Content-Type" => 'application/json'}`
  * **Request content:**
```
{
    "name": "Academy Awards",
    "description": "for a great film"
}
```

* **Success Response:**
  * **Code:** 200 <br />
  * **Content:** 
```
{
    "id": 3,
    "name": "Academy Award",
    "description": "for a great film",
    "date": "2016-11-06",
    "user_id": 2,
    "created_at": "2016-11-15T22:43:32.514Z",
    "updated_at": "2016-11-15T22:43:32.514Z",
    "url": "http://localhost:3000/awards/3.json"
}
```

* **Error Response:**

  * **Code:** 400 <br />
    **Content:**
```
{
    errors: {
        "date": ["can't be blank"]
    }
}
```

* **Sample Call:**

  `curl -XPUT -H 'Content-Type: application/json' -d '{"name":"Academy Award","description":"for a great film"}' 'http://cis557-chenjr95.c9users.io:8080/awards/1.json'`