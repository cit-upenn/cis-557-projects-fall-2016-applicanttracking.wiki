* **URL**

  `/awards.json`

* **Method:**
  `POST`
  
* **Data Params:**

  * **Request header:** `{"Content-Type" => 'application/json'}`
  * **Request content:**
```
{
    "name": "Oscars",
    "description": "an awesome award",
    "date": "2016-11-06",
    "user_id": 2,
}
```

* **Success Response:**
  * **Code:** 201 <br />
  * **Content:** 
```
{
    "id": 3,
    "name": "Oscars",
    "description": "an awesome award",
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
        "user": ["This user doesn't exist"]
    }
}
```

* **Sample Call:**

  `curl -XPOST -H 'Content-Type: application/json' -d '{ "name": "Oscars", "description": "an awesome award", "date": "2016-11-06", "user_id": 2}' 'http://cis557-chenjr95.c9users.io:8080/awards.json'`