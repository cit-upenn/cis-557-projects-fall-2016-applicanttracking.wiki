**Questions Schema**
  
* **Table name:**
 `customs`

* **Table Columns:**

```
id         :integer          not null, primary key
user_id    :integer
data       :string
created_at :datetime         not null
updated_at :datetime         not null
datatype   :string
```

* **Required Fields/Validations:**
  * **data** 
     * must be present 
  * **datatype** 
     * must be present
  * **user** 
     * **user_id** must be present in _users_ table
 