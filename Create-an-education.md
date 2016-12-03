* **URL**

  `api/v1/educations.json`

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
    "start": "2016-11-15",
    "end_date": "2016-11-15",
    "current": true,
    "degree": "Bachelor's",
    "school": "University of Pennsylvania",
    "gpa": 3.12,
    "major": "Computer Science",
    "minor": "N/A",
    "user_id": 2
}
```

* **Success Response:**
  * **Code:** 201 <br />
  * **Content:** 
```
{
    "id": 3,
    "start": "2016-11-15",
    "end_date": "2016-11-15",
    "current": true,
    "degree": "Bachelor's",
    "school": "University of Pennsylvania",
    "gpa": 3.12,
    "major": "Computer Science",
    "minor": "N/A",
    "user_id": 2
    "created_at": "2016-11-15T23:02:43.297Z",
    "updated_at": "2016-11-15T23:02:43.297Z",
    "url": "http://localhost:3000/educations/3.json"
}
```

* **Error Response:**

  * **Code:** 400 <br />
    **Content:** 
```
{
    errors: {
        "start": ["can't be blank"]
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

  `curl -XPOST -H 'Content-Type: application/json' -H 'access-token: Oj213oDL5VZrili9kZz21g' -H 'client: 86KT-1rrcsusyUEJj7KdBQ' -H "uid: john@email.com" -H 'Token-Type: Bearer' -d '{ "start": "2016-11-15", "end_date": "2016-11-15", "current": true, "degree": "Bachelors", "school": "University of Pennsylvania", "gpa": 3.12, "major": "Computer Science", "minor": "N/A", "user_id": 2}' 'https://young-waters-82488.herokuapp.com/api/v1/educations.json'`