# User-facing routes

## /login
* GET /login
* POST /login -> redirect to /questions

## /signup
* GET /signup
* POST /signup -> redirect to /questions

## /account/:id
* GET /account/:id -> user can see their own username and questions; user can navigate to questions
* DELETE /account/:id -> user deletes their account from the database -> redirect to /

## /
* GET /
* landing page with info about pot overflow
* has nav bar with sign up, login, log out (if already logged in), demo log in, team contact info
* has a dropdown with links to get to questions
* option to bring users to / on all other pages

## /questions
* GET /questions display n most recent questions
* GET /questions button to ask a question -> redirect to /questions/ask

## /questions/:id(\\d+)
* GET /questions/:id(\\d+) -> return the question + all of its answers
* POST /questions/:id(\\d+)/upvote
* DELETE /questions/:id(\\d+)/upvote
* POST /questions/:id(\\d+)/downvote
* DELETE /questions/:id(\\d+)/downvote
* POST /answers/:id(\\d+)/upvote
* DELETE /answers/:id(\\d+)/upvote
* POST /answers/:id(\\d+)/downvote
* DELETE /answers/:id(\\d+)/downvote

## /questions/ask
* GET /questions/ask display a form to ask a question
* POST /questions/ask creates a new question, redirects to /questions/:id
