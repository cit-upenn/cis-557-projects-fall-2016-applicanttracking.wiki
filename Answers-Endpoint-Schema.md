#Tentative
**Answers Schema**
  
* **Table name:**
 `answers`

* **Table Columns:**

```
id           :integer          not null, primary key
text_answer  :text
data_type    :string
video_answer :binary
question_id  :integer
user_id      :integer
created_at   :datetime         not null
updated_at   :datetime         not null
```

* **Required Fields/Validations:**
  * **text_answer or video answer** 
     * one of the two must be present (but it is ok to have both present)
  * **data_type** 
     * must be present (possible choice can be "text", "video", "both")
  * **question** 
     * **question_id** must be present in _questions_ table
  * **user** 
     * **user_id** must be present in _users_ table
