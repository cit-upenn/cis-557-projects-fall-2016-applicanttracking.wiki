* **URL**

  `/answers/:id/upload`

* **Method:**
  `POST`
  
* **Data Params:**

  * **Request header:** `{"Content-Type" => 'multipart/form-data'}`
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

* **Sample Call:**

  `curl -H 'Content-Type: multipart/form-data' -XPOST -F video=@test.mp4 http://localhost:3000/answers/1/upload'`