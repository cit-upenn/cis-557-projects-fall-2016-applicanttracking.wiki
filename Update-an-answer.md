* **URL**

  `api/v1/answers/:id.json`

* **Method:**
  `PATCH/PUT`
  
* **Data Params:**

  * **Request header:** 
     * `{"Content-Type" => 'application/json'}`
     * `{"Access-Token" => Oj213oDL5VZrili9kZz21g}`
     * `{"Client" => 86KT-1rrcsusyUEJj7KdBQ}`
     * `{"Uid" => john@email.com}`
     * `{"Token-Type" => Bearer}`

  * **Request content:**
```
{
    "data_type": "video",
}
```

* **Success Response:**
  * **Code:** 200 <br />
  * **Content:** 
```
{
    "id": 3,
    "text_answer": "this is a test",
    "data_type": "video",
    "question_id": 2,
    "user_id": 1,
    "created_at": "2016-12-10T23:30:01.551Z",
    "updated_at": "2016-12-10T23:38:56.546Z",
    "url": "http://localhost:3000/answers/3.json"
}
```

* **Error Response:**

  * **Code:** 400 <br />
    **Content:**
```
{
    errors: {
        "data_type": ["can't be blank"]
    }
}
```

   * **Code:** 401 <br />
     **Content:** 
```
{
    errors: {
        ["Authorized users only."]
    }
}
```

* **Sample Call:**

  `curl -XPUT -H 'Content-Type: application/json' -H 'access-token: Oj213oDL5VZrili9kZz21g' -H 'client: 86KT-1rrcsusyUEJj7KdBQ' -H "uid: john@email.com" -H 'Token-Type: Bearer' -d '{"data_type": "video"}' 'https://young-waters-82488.herokuapp.com/api/v1/answers/3.json'`