# API-Routes
###  This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.
----
## Upvotes

- A logged in user can upvote a comment or an answer
    - POST /api/question/:id/upvotes
    - POST /api/answers/:id/upvotes
    - DELETE /api/question/:id/upvotes
    - DELETE /api/answers/:id/upvotes


## Downvotes

- A logged in user can downvote a comment or an answer
    - POST /api/question/:id/downvotes
    - POST /api/answers/:id/downvotes
    - DELETE /api/question/:id/downvotes
    - DELETE /api/answers/:id/downvotes

## Questions

- A logged in user can ask questions and view new questions without refreshing the page
    - GET /api/questions
    - POST /api/questions

## Answers

- A logged in user can view new answers without refreshing the page
    - POST /api/answers
    - GET /api/answers
