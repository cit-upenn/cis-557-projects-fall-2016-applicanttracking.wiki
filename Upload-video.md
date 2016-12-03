* **URL**

  `api/v1/answers/:id/upload`

* **Method:**
  `POST`
  
* **Data Params:**

  * **Request header:** 
     * `{"Content-Type" => 'multipart/form-data'}`
     * `{"Access-Token" => Oj213oDL5VZrili9kZz21g}`
     * `{"Client" => 86KT-1rrcsusyUEJj7KdBQ}`
     * `{"Uid" => john@email.com}`
     * `{"Token-Type" => Bearer}`

  * **Request content:**
```
{
    "video" : video.mp4
}
```

* **Success Response:**
  * **Code:** 200 <br />
  * **Content:** 
```
{
    "id": 1,
    "text_answer": "N/A",
    "data_type": "video",
    "question_id": 2,
    "user_id": 2,
    "created_at": "2016-11-06T22:25:10.723Z",
    "updated_at": "2016-11-27T04:22:06.458Z",
    "video_file_name": "test.mp4",
    "video_content_type": "video/mp4",
    "video_file_size": 1101570,
    "video_updated_at": "2016-11-27T04:22:06.438Z"
}
```

* **Error Response:**

  * **Code:** 422 <br />
    **Content:** 
```
{
    errors: {
        "question_id": ["Question doesn't exist"]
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

  `curl -XPOST -H 'Content-Type: multipart/form-data' -H 'access-token: Oj213oDL5VZrili9kZz21g' -H 'client: 86KT-1rrcsusyUEJj7KdBQ' -H "uid: john@email.com" -H 'Token-Type: Bearer' -F video=@test.mp4 'https://young-waters-82488.herokuapp.com/api/v1/answers/1/upload'`