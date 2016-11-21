**Questions Schema**
  
* **Table name:**
 `questions`

* **Table Columns:**

```
id            :integer          not null, primary key
question_type :string
prompt        :string
created_at    :datetime         not null
updated_at    :datetime         not null
```

* **Required Fields/Validations:**
  * **question_type** 
     * must be present 
  * **prompt** 
     * must be present
 