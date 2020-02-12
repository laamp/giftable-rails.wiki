# Back-end Routes

## API Endpoints

### `users`

- `GET /api/users/:id` -- retrieve a user's public information
- `POST /api/users` -- create a new user

### `session`

- `POST /api/session` -- log a user in
- `DELETE /api/session` -- log a user out

### `lists`

- `GET /api/lists` -- get all of a user's gift lists
- `GET /api/lists/:id` -- get a list's associated gifts and users
- `POST /api/lists` -- create a new list for the current user
- `POST /api/lists/:id/user` -- share a gift list with a user
- `PATCH /api/lists/:id` -- update a list's information
- `DELETE /api/lists/:id` -- deletes a list and its gifts

### `gifts`

- `POST /api/gifts` -- create a new gift
- `PATCH /api/gifts/:id` -- update a gift's information
- `DELETE /api/gifts/:id` -- delete a gift