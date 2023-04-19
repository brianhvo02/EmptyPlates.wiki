# Backend Routes

## HTML

- `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`

- `GET /api/users` - returns the info of the current logged in user
- `POST /api/users` - sign up

### `session`

- `GET /api/session` - restore session
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `restaurants`

- `GET /api/restaurants` - returns info of restaurants, filtered by query string for search
- `GET /api/restaurants/:url_id` - returns info of a given restaurant
- `POST /api/restaurants` - creates a restaurant, can only be done by an owner
- `PATCH /api/restaurants` - edits a restaurant, can only be done by an owner
- `DELETE /api/restaurants` - deletes a restaurant, can only be done by an owner

### `reservations`

- `GET /api/reservations` - returns info of current user's reservations, only accessible when logged in
- `GET /api/reservations/:id` - returns info of a given reservation, only viewable when the user or restaurant "owns" that reservation
- `POST /api/reservation` - creates a reservation, can be done if not logged in
- `PATCH /api/restaurants` - edits a reservation, can be done if not logged in
- `DELETE /api/restaurants` - deletes a reservation, can be done if not logged in