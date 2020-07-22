# Backend Routes
## HTML
`GET /` `StaticPagesController#root`
## API Endpoints
### `users`
`GET /api/users` - display all users
<br>
`POST /api/users` - sign up
### `session`
`POST /api/session` - log in
<br>
`DELETE /api/session` - log out
### `questions`
`GET /api/questions` - returns relevant questions based on search request(filtered by data/params)
<br>
`GET /api/questions/:id` - returns question
<br>
`POST /api/questions` - creates a question
<br>
`PATCH /api/questions/:id` - edit a question
<br>
`DELETE /api/questions/:id` - remove a question
### `answers`
`GET /api/questions/:id/answers` - returns question's answers
<br>
`POST /api/questions/:id/answers` - creates an answer
<br>
`PATCH /api/questions/:id/answers/:id` - edit an answer
<br>
`DELETE /api/questions/:id/answers/:id` - remove an answer


