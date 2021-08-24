# API-Routes

This app uses the following API routes to dynamically update the page to create a modern feeling experience for users.

## Polls

* A logged-in user may Create, Edit, or Delete a Should-I poll, adding, removing or updating it on/from their Polls without causing a refresh/redirect.

  * `GET /api/shoulds`
  * `POST /api/shoulds`
  * `PUT /api/shoulds/:id`
  * `DELETE /api/shoulds/:id`

## Poll Votes

* A logged-in business can Add, Update, or Delete a Vote with visible confirmation without causing a refresh/redirect.
  
  * `GET /api/shoulds/:id/options/`
  * `POST /api/shoulds/:id/options/`
  * `PUT /api/shoulds/:id/options/:id/:vote_id`
  * `DELETE /api/shoulds/:id/options/:id/:vote_id`

## Poll Comments

* A logged-in user can Add, Update, or Delete a Comment on a Poll with visible confirmation without causing a refresh/redirect.
  
  * `GET /api/shoulds/:id/comments`
  * `POST /api/shoulds/:id/comments`
  * `PUT /api/should/:id/comments/:id`
  * `DELETE /api/should/:id/comments/:id`