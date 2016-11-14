* **URL**

  `/users/:id.json`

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
    **Content:** `{"errors":"User doesn't exist"}`

* **Sample Call:**

  `curl -XDELETE -H 'Content-Type: application/json' 'http://cis557-chenjr95.c9users.io:8080/users/10.json'`