* **URL**

  `api/v1/answers.json`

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
    "user_id": 2,
    "question_id": 2,
    "data_type": "text",
    "text_answer": "something something"
}
```


* **Success Response:**
  * **Code:** 201 <br />
  * **Content:** 
```
{
    "id": 1,
    "user_id": 2,
    "question_id": 2,
    "data_type": "text",
    "text_answer": "something something"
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

  `curl -XPOST -H 'Content-Type: application/json' -H 'access-token: Oj213oDL5VZrili9kZz21g' -H 'client: 86KT-1rrcsusyUEJj7KdBQ' -H "uid: john@email.com" -H 'Token-Type: Bearer' -d '{"user_id": 2,"question_id": 2,"data_type": "text","text_answer": "something something"}' 'https://young-waters-82488.herokuapp.com/api/v1/answers.json'`