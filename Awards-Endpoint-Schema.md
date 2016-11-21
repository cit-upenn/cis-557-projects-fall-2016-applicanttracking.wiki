**Award Schema**
  
* **Table name:**
 `awards`

* **Table Columns:**

```
id          :integer          not null, primary key
name        :string
description :string
date        :date
user_id     :integer
created_at  :datetime         not null
updated_at  :datetime         not null
```

* **Required Fields/Validations:**
  * **date** 
     * must be present 
     * date must be before present day.
  * **name** 
     * must be present
  * **user** 
     * must be present (user_id must be present in users table )
  * **description **
     * must be present