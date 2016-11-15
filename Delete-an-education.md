* **URL**

  `/educations/:id.json`

* **Method:**
  `DELETE`
  
* **Data Params:**

  * Request header: `{"Content-Type" => 'application/json'}`

* **Success Response:**
  * **Code:** 200 <br />
  * **Content:** 
```
{}
```

* **Error Response:**

  * **Code:** 400 <br />
    **Content:** `{"errors":"Education doesn't exist"}`

* **Sample Call:**

  `curl -XDELETE -H 'Content-Type: application/json' 'http://cis557-chenjr95.c9users.io:8080/educations/10.json'`