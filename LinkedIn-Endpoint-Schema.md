**LinkedIn Schema**
  
* **Table name:**
 `linkedins`

* **Table Columns:**

```
id         :integer          not null, primary key
path       :string
username   :string
user_id    :integer
created_at :datetime         not null
updated_at :datetime         not null
```

* **Required Fields/Validations:**
  * **path** 
     * must be present 
  * **user** 
     * **user_id** must be present in _users_ table
