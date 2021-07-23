# API-Routes
###  This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.
----
## Upvotes & Downvotes

- A logged in user can upvote a comment or an answer
    - POST /api/question/:id/votes
    - POST /api/answers/:id/votes
    - DELETE /api/question/:id/votes
    - DELETE /api/answers/:id/votes