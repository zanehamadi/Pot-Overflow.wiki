# User-facing routes

## /login
* GET /login
* POST /login -> redirect to /questions

## /signup
* GET /register
* POST /register -> redirect to /questions

## /accounts/:id
* GET /accounts/:id -> user can see their own username and questions; user can navigate to questions
* DELETE /accounts/:id -> user deletes their account from the database -> redirect to /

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

## /questions/ask
* GET /questions/ask display a form to ask a question
* POST /questions/ask creates a new question, redirects to /questions/:id
