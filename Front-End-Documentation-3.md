# User Facing Routes
## `/login`
This page allows you to log in using a form
* `GET /login`
* `POST /login`

## `/signup`
This page allows you to register a new account using a form
* `GET /signup`
* `POST /signup`

## `/`
This page display the ten most popular questions from this week. There is a navbar that allows you to search for questions based on title/tags, allows you to log in and out and ask a question.
* `GET /`
* `POST /login`
* `POST /logout`
* `GET /questions`

## `/questions`
This page allows you to view all questions and ask your own
* `POST /questions`

## `/questions/:id`
This page allows you to view all details about a specific question, its answers and all comments on those answers, if you are a logged in user and are on your question page you can update/delete your question as well. You can also answer questions on this page, or post comments on answers.
* `GET /questions/:id`
* `POST /questions/:id/answers`
* `POST /answers/:id/comments`
* `PUT/PATCH /questions/:id`
* `DELETE /questions/:id`

