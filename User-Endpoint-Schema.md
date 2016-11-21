**User Schema**
  
* **Table name:**
 `users`

* **Table Columns:**

```
id             :integer          not null, primary key
first_name     :string
middle_name    :string
last_name      :string
dob            :date
phone          :integer
email          :string
street_address :string
city           :string
state          :string
country        :string
zipcode        :string
created_at     :datetime         not null
updated_at     :datetime         not null
submitted      :boolean
```

* **Required Fields/Validations:**
  * **first_name** 
     * must be present 
  * **last_name** 
     * must be present
  * **dob** 
     * must be present
  * **phone** 
     * must be present
  * **email** 
     * must be present
  * **street_address** 
     * must be present
  * **city** 
     * must be present
  * **state** 
     * must be present
  * **country** 
     * must be present
  * **zipcode** 
     * must be present
  
