# Postgres Database Schema
## `users`
| column name   | data type| details                   |
| ------------- |:--------:| -------------------------:|
| id            | integer  | not null, primary key     |
| display_name  | string   |                           |
| email         | string   | not null, indexed, unique |
| password_digest| string  | not null                 |
| session_token | string   | not null, indexed, unique |
| created_at    | datetime | not null                  |
| updated_at    | datetime | not null                  |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## `questions`
| column name   | data type| details                   |
| ------------- |:--------:| -------------------------:|
| id            | integer  | not null, primary key     |
| title         | string   | not null                  |
| body          | string   | not null                  |
| author_id     | integer  | not null, indexed, foreign key|
| answer_id     | integer  | indexed, foreign key      |
| created_at    | datetime | not null                  |
| updated_at    | datetime | not null                  |

* author_id references users
* answer_id references answers
* index on author_id, answer_id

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

## `vote`
| column name   | data type| details                   |
| ------------- |:--------:| -------------------------:|
| id            | integer  | not null, primary key     |
| user_id       | integer  | not null, indexed, foreign key|
| answer_id     | integer  | not null, indexed, foreign key|
| vote          | boolean  | not null                  |
| created_at    | datetime | not null                  |
| updated_at    | datetime | not null                  |
* user_id references users
* answer_id references answers
* index on [user_id, answer_id], unique: true


