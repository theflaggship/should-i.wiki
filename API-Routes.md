# API-Routes

This app uses the following API routes to dynamically update the page to create a modern feeling experience for users.

## Polls

* A logged-in user may Create, Edit, or Delete a Should-I poll, adding, removing or updating it on/from their Polls without causing a refresh/redirect.

  * `GET /api/polls`
  * `POST /api/polls`
  * `PUT /api/polls/:id`
  * `DELETE /api/polls/:id`

## Poll Votes

* A logged-in business can Add, Update, or Delete a Vote with visible confirmation without causing a refresh/redirect.
  
  * `GET /api/polls/:id/options/`
  * `POST /api/polls/:id/options/`
  * `PUT /api/polls/:id/options/:id/:vote_id`
  * `DELETE /api/polls/:id/options/:id/:vote_id`

## Poll Comments

* A logged-in user can Add, Update, or Delete a Comment on a Poll with visible confirmation without causing a refresh/redirect.
  
  * `GET /api/polls/:id/comments`
  * `POST /api/polls/:id/comments`
  * `PUT /api/polls/:id/comments/:id`
  * `DELETE /api/polls/:id/comments/:id`