_tentative columns italicized_

\** foreign keys

## Users

Column|Type|Details
-|-|-
id|integer|null:false (primary key)
name|string|null:false
email|string|null:false, uniq (indexed)
created_at|	datetime| null:false
updated_at|	datetime| null:false
default_notebook_id|integer|null:false, default to 'your first notebook' id
password_digest|string|null:false
session_token|string|null:false, uniq (indexed)
_image_url_|_string_|_defaults to generic img_|

* `.index [:email, :password_digest], uniq:true`
* `.index :session_token, uniq:true`
* `.index :email, uniq:true`
* `has_many :notes, foreign_key:author_id`
* `has_many :notebooks, foreign_key:author_id`
* `has_many :tags, foreign_key:author_id`
* `has_many :reminders`
* `belongs_to :default_notebook, className: :Notebook`


## Notes

Column|Type|Details
-|-|-
id|integer|null:false (primary key)
title|string|defaults to "untitled"
content|text|null:false, defaults to ""
\*author_id|integer|null:false
\*notebook_id|integer|null:false
created_at|	datetime| null:false
updated_at|	datetime| null:false
_deleted_at_|	_datetime_| _framework for trash folder_
_fav_|_boolean_|_null:false, defaults to false_
_size_|_integer_|_null:false, defaults to empty note size_
<del>_url_</del>|<del>_string_</del>|<del>_null:false_</del>

* `belongs_to :author, foreign_key: :author_id, class_name:User `
* `belongs_to :notebook`
* `has_one :reminder`
* `has_many :taggings`
* `has_many :tags, through: taggings`


## Notebooks

Column|Type|Details
-|-|-
id|integer|null:false (primary key)
title|string|defaults to "untitled"
\*author_id|integer|null:false
created_at|	datetime| null:false
updated_at|	datetime| null:false
_fav_|_boolean_|_null:false, defaults to false_

* `belongs_to :author, foreign_key: :author_id, class_name:User `
* `has_many :notes`


## Tags

Column|Type|Details
-|-|-
id|integer|null:false (primary key)
title|string|defaults to "untitled"
\*author_id|integer|null:false
created_at|	datetime| null:false
updated_at|	datetime| null:false
_fav_|_boolean_|_null:false, defaults to false_

* `belongs_to :author, foreign_key: :author_id, class_name:User `
* `has_many :taggings`
* `has_many :notes, through: :taggings`


## Reminders

Column|Type|Details
-|-|-
id|integer|null:false (primary key)
\*note_id|integer|null:false
\*user_id|integer|null:false
done|boolean|null:false, defaults to false
done_date|	datetime| _may not need done field if done_date is captured_ 
due_date|	datetime| 
created_at|	datetime| null:false
updated_at|	datetime| null:false


* `belongs_to :note`
* `belongs_to :user`

## Taggings 
Column|Type|Details
-|-|-
id|integer|null:false (primary key)
\*note_id|integer|null:false
\*tag_id|integer|null:false
created_at|	datetime| null:false
updated_at|	datetime| null:false

* `belongs_to :note`
* `belongs_to :tag `