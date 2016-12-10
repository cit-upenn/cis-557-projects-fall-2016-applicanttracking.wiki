* **URL**

  `api/v1/answers/type/:data_type.json`

* **Method:**
  `GET`
  
* **Data Params:**

  * Request header: 
     * `{"Content-Type" => 'application/json'}`
     * `{"Access-Token" => Oj213oDL5VZrili9kZz21g}`
     * `{"Client" => 86KT-1rrcsusyUEJj7KdBQ}`
     * `{"Uid" => john@email.com}`
     * `{"Token-Type" => Bearer}`

* **Success Response:**
  * **Code:** 200 <br />
  * **Content:** 
```
[{
    "id": 2,
    "text_answer": "something",
    "data_type": "text",
    "question_id": 2,
    "user_id": 1,
    "created_at": "2016-12-10T23:24:11.913Z",
    "updated_at": "2016-12-10T23:24:11.913Z",
    "url": "http://localhost:3000/answers/2.json"
}, {
    "id": 3,
    "text_answer": "this is a test",
    "data_type": "text",
    "question_id": 2,
    "user_id": 1,
    "created_at": "2016-12-10T23:30:01.551Z",
    "updated_at": "2016-12-10T23:30:01.551Z",
    "url": "http://localhost:3000/answers/3.json"
}]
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

  `curl -H 'Content-Type: application/json'  -H 'access-token: Oj213oDL5VZrili9kZz21g' -H 'client: 86KT-1rrcsusyUEJj7KdBQ' -H "uid: john@email.com" -H 'Token-Type: Bearer' 'https://young-waters-82488.herokuapp.com/api/v1/answers/type/text.json'`