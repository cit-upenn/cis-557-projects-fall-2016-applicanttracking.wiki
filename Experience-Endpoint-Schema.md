**Experience Schema**
  
* **Table name:**
 `experiences`

* **Table Columns:**

```
id          :integer          not null, primary key
start       :date
current     :boolean
title       :string
company     :string
description :string
user_id     :integer
created_at  :datetime         not null
updated_at  :datetime         not null
end_date    :date
```

* **Required Fields/Validations:**
  * **start** 
     * must be present 
     * must be before present day
     * must be before **end_date**
  * **end_date** 
     * must be present
     * must be before present day
     * must be after **start**
  * **title** 
     * must be present
  * **company** 
     * must be present
  * **description** 
     * must be present
  * **user** 
     * **user_id** must be present in _users_ table
