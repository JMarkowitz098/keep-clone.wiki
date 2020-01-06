## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |        
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ has_many `notes`
+ has_many `tags`

## `notes`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `title`           | string    | indexed                   |
| `body`            | string    | indexed                   | 
| `position`        | integer   | not null                  | 
| `color`           | string    | not null                  | 
| `done`            | boolean   |                           | 
| `author_id`       | string    | not null, indexed, foreign key|         
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ `author_id` references `users`
+ `tag_ids` references `tags`
+  has_many `tags`
+  belongs_to `user`

## `tags`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null, indexed, unique |
| `user_ids`        | array     | indexed, foreign key      |  
| `note_ids`        | array     | indexed, foreign key      |           
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ `note_ids` references `notes`
+  belongs_to `note`, `user`

## `notes-tags-joins`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `note_id`         | integer   | not null, foreign key     |
| `tag_id`          | integer   | not null, foreign key     |           
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ `note_id` references `notes`
+ `tag_id` references `tags`

## `tags-users-joins`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`         | integer   | not null, foreign key     |
| `tag_id`          | integer   | not null, foreign key     |           
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ `user_id` references `users`
+ `tag_id` references `tags`