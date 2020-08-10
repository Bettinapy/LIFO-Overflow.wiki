# Postgres Database Schema
## `users`
| column name   | data type| details                   |
| ------------- |:--------:| -------------------------:|
| id            | integer  | not null, primary key     |
| username      | string   | not null                  |
| email         | string   | not null, indexed, unique |
| password_digest      | string   | not null                  |
| session_token      | string   | not null                  |
| created_at    | datetime | not null                  |
| updated_at    | datetime | not null                  |
* index on email, unique: true


## `questions`
| column name   | data type| details                   |
| ------------- |:--------:| -------------------------:|
| id            | integer  | not null, primary key     |
| title         | string   | not null                  |
| body          | string   | not null                  |
| author_id     | integer  | not null, indexed, foreign key|
| created_at    | datetime | not null                  |
| updated_at    | datetime | not null                  |

* author_id references users
* index on author_id

## `answers`
| column name   | data type| details                   |
| ------------- |:--------:| -------------------------:|
| id            | integer  | not null, primary key     |
| body          | string   | not null                  |
| author_id     | integer  | not null, indexed, foreign key|
| question_id   | integer  | not null, indexed, foreign key|
| created_at    | datetime | not null                  |
| updated_at    | datetime | not null                  |
* author_id references users
* question_id references questions
* index on author_id, question_id

## `vote` (polymorphic)
| column name   | data type| details                   |
| ------------- |:--------:| -------------------------:|
| id            | integer  | not null, primary key     |
| user_id       | integer  | not null, indexed, foreign key|
| voteable_type | string   | not null, indexed, foreign key|
| voteable_id   | integer  | not null, indexed, foreign key|
| value         | integer  | not null                  |
| created_at    | datetime | not null                  |
| updated_at    | datetime | not null                  |
* user_id references users
* voteable_type and voteable_id reference to answers/questions
* index on user_id
* index on [voteable_type, voteable_id]

