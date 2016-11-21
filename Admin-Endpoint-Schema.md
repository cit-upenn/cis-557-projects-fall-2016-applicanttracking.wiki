**Admin Schema**
  
* **Table name:**
 `admins`

* **Table Columns:**

```
 id             :integer          not null, primary key
 api_auth_token :string
 email          :string
 first_name     :string
 middle_name    :string
 last_name      :string
 created_at     :datetime         not null
 updated_at     :datetime         not null
```

* **Required Fields/Validations:**
```
  * **first_name** 
     * validation: must be present 
  * **last_name** 
     * validation: must be present
  * **email** 
     * validation: must be present
```
