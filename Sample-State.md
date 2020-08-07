```ruby
{
  entities: {
 questions: {
       1: {
            id: 1,
         title: "Understanding the Rails Authenticity Token",
          body: "I am running into some issues regarding the Authenticity Token in Rails, as I have many times now.",
      authorId: 1,
      answerId: [3,5],
     upvoterId: [11,12],
   downvoterId: [13,15],
         votes: 0
          }
    },
   answers: {
       1: {
            id: 1,
          body: "When the user views a form to create, update, or destroy a resource, the Rails app creates a random 
                 authenticity_token, stores this token in the session, and places it in a hidden field in the form.",
      authorId: 3,
    questionId: 1,
     upvoterId: [14,15],
   downvoterId: [18,19],
         votes: 0
          }
    }
     users: {
      1: {
                  id: 1,
         displayName: "HackDeveloper",
               email: "developer@gmail.com",
 authoredQuestionIds: [1,3],
   authoredAnswerIds: [11,13],
   upvoteQuestionIds: [14,15],
 downvoteQuestionIds: [17,18]
        }
      },
   },
     ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    questionForm: ["Question title cannot be blank"],
  },
  session: { currenUserId: 1}
 } 

```