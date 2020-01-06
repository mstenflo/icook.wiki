# `users`
|column name|data type|details|
|-|-|-|
|`id`|integer|not null, primary key|
|`username`|string|not null, indexed, unique|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `username, unique: true`
* index on `session_token, unique: true`

# `recipes`
|column name|data type|details|
|-|-|-|
|`id`|integer|not null, primary key|
|`title`|string|not null|
|`category`|string|not null|
|`body`|text|not null|
|`author_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

Recipes will also contain a cover image and images within the body. Not sure if this goes in this table or if it's just referenced from the body...

* `author_id` references `users`
* index on `author_id`

# `comments`
|column name|data type|details|
|-|-|-|
|`id`|integer|not null, primary key|
|`body`|text|not null|
|`user_id`|integer|not null, indexed, foreign key|
|`project_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `user_id` references `users`
* `project_id` references `projects`
* index on `[user_id, project_id], unique: true`