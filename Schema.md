# `users`
|column name|data type|details|
|-|-|-|
|`id`|integer|not null, primary key|
|`username`|string|not null, indexed, unique|
|`email`|string|not null, indexed, unique|
|`country`|string|not null, indexed, unique|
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

* `author_id` references `users`
* index on `author_id`

# `steps`
|column name|data type|details|
|-|-|-|
|`id`|integer|not null, primary key|
|`body`|text|not null|
|`recipe_id`|integer|not null, indexed, foreign key|

* `recipe_id` references `recipes`

# `comments`
|column name|data type|details|
|-|-|-|
|`id`|integer|not null, primary key|
|`body`|text|not null|
|`user_id`|integer|not null, indexed, foreign key|
|`recipe_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `user_id` references `users`
* `recipe_id` references `recipes`
* index on `[user_id, project_id], unique: true`