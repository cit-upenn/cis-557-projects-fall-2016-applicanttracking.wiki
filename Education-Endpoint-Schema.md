**Education Schema**
  
* **Table name:**
 `educations`

* **Table Columns:**

```
id         :integer          not null, primary key
start      :date
current    :boolean
degree     :string
school     :string
gpa        :float
major      :string
minor      :string
user_id    :integer
created_at :datetime         not null
updated_at :datetime         not null
end_date   :date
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
  * **degree** 
     * must be present
  * **school** 
     * must be present
  * **gpa** 
     * must be present
     * must be a number
     * must be greater than 0.0 and less than or equal to 4.0
  * **major** 
     * must be present
  * **user** 
     * **user_id** must be present in _users_ table
