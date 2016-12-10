* **URL**

  `api/v1/questions.json`

* **Method:**
  `POST`
  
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
    "question_type": "technical",
    "prompt": "What is a hash?"
}
```


* **Success Response:**
  * **Code:** 201 <br />
  * **Content:** 
```
{
    "id": 1,
    "question_type": "technical",
    "prompt": "What is a hash?",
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
        "question_type": ["can't be blank"]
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

  `curl -XPOST -H 'Content-Type: application/json' -H 'access-token: Oj213oDL5VZrili9kZz21g' -H 'client: 86KT-1rrcsusyUEJj7KdBQ' -H "uid: john@email.com" -H 'Token-Type: Bearer' -d '{"question_type": "technical","prompt": "What is a hash?"}' 'https://young-waters-82488.herokuapp.com/api/v1/questions.json'`