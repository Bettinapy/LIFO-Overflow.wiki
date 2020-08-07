## Frontend Routes
Our components are organized as follows:
* `Root`
  * `App`
    * `Header`
    * Components
    * `Footer`

Render the following routes between `Header` and `Footer`:
* `/`
  * `Splash`
* `/users/signup`
  * `SessionForm`
* `/users/login`
  * `SessionForm`
* `/questions`
  * `QuestionIndex`
    * `QuestionIndexItem`
* `/questions/ask`
  * `QuestionForm`
* `/questions/:questionId`
  * `QuestionShow`
  * `AnswerShow`
  * `AnswerForm`
* `/answers/:answerId/edit`
  * `AnswerEdit`
* `/search/` e.g. `search?q=what+is+the+difference`
  * `SearchForm`
