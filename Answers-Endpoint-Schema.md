#Tentative
**Answers Schema**
  
* **Table name:**
 `answers`

* **Table Columns:**

```
id           :integer          not null, primary key
text_answer  :text
data_type    :string
question_id  :integer
user_id      :integer
created_at   :datetime         not null
updated_at   :datetime         not null
video_file_name    :string
video_content_type :string
video_file_size    :integer
video_updated_at   :datetime
```

* **Required Fields/Validations:**
  * **data_type** 
     * must be present (possible choice can be "text", "video", "both")
  * **question** 
     * **question_id** must be present in _questions_ table
  * **user** 
     * **user_id** must be present in _users_ table