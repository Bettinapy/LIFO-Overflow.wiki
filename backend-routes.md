# Backend Routes
## API Endpoints
### `users`
`GET /api/users/current` - display the current user
<br>
`POST /api/users/register` - sign up
### `session`
`POST /api/users/login` - log in
### `carrier_posts`
`GET /api/carrier_posts`
<br>
`GET /api/carrier_posts/:id` - returns question
<br>
`POST /api/questions` - creates a question
<br>
`PATCH /api/questions/:id` - edit a question
<br>
`DELETE /api/questions/:id` - remove a question
### `answers`
`POST /api/questions/:id/answers` - creates an answer
<br>
`PATCH /api/questions/:id/answers/:id` - edit an answer
<br>
`DELETE /api/questions/:id/answers/:id` - remove an answer
### `vote`
`POST /api/questions/:id/upvote` - upvote a question
`POST /api/questions/:id/downvote` - downvote a question
`POST /api/questions/:question_id/answers/:id/upvote` - upvote an answer
`POST /api/questions/:question_id/answers/:id/downvote` - downvote an answer


