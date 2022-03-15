# API Routes

## User Auth
* Authenticates a user.
  * `GET /api/auth/`

* Logs a user in.
  * `GET /api/auth/login`

* Logs out a user.
  * `GET /api/auth/logout`

* Creates a new user and logs them in.
  * `POST /api/auth/signup`


## Boards
* Get all user Boards.
  * `GET /api/boards/`

* Create a Board.
  * `POST /api/boards/`

* Edit a Board.
  * `PUT /api/boards/:id`

* Delete a Board.
  * `DELETE /api/boards/:id`


## Pins
* Get all user Pins.
  * `GET /api/pins/`

* Create a Pin.
  * `POST /api/pins/`

* Edit a Pin.
  * `PUT /api/pins/:id`

* Delete a Pin.
  * `DELETE /api/pins/:id`



## Comments
* Get all pins comments.
  * `GET /api/comments/`

* Create a comment.
  * `POST /api/comments/`

* Edit a comment.
  * `PUT /api/comments/:id`

* Delete a comment.
  * `DELETE /api/comments/:id`


## Follows
* Follow a user.
  * `POST /api/users/:user_id/follow`

* Unfollow a user.
  * `DELETE /api/users/:user_id/unfollow`
