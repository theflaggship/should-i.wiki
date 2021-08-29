# API-Routes

This app uses the following API routes to dynamically update the page to create a modern feeling experience for users.

## Polls

* A logged-in user may Create, Edit, or Delete a Should-I poll, adding, removing or updating it on/from their Polls without causing a refresh/redirect.

  * `GET /api/polls`
  * `POST /api/polls`
  * `PUT /api/polls/:poll_id`
  * `DELETE /api/polls/:poll_id`

## Poll Options

* A logged-in business can Add, Update, or Delete a Vote with visible confirmation without causing a refresh/redirect.
  
  * `GET /api/polls/:poll_id/options/`
  * `POST /api/polls/:poll_id/options/`
  * `PUT /api/polls/:poll_id/options/:option_id/`
  * `DELETE /api/polls/:poll_id/options/:option_id/`

## Option Votes

* A logged-in business can Add, Update, or Delete a Vote with visible confirmation without causing a refresh/redirect.
  
  * `GET /api/polls/:poll_id/options/:option_id/votes`
  * `POST /api/polls/:poll_id/options/:option_id/votes`
  * `PUT /api/polls/:poll_id/options/:option_id/votes/:vote_id`
  * `DELETE /api/polls/:poll_id/options/:option_id/votes/:vote_id`

## Poll Comments

* A logged-in user can Add, Update, or Delete a Comment on a Poll with visible confirmation without causing a refresh/redirect.
  
  * `GET /api/polls/:poll_id/comments`
  * `POST /api/polls/:poll_id/comments`
  * `PUT /api/polls/:poll_id/comments/:comment_id`
  * `DELETE /api/polls/:poll_id/comments/:comment_id`