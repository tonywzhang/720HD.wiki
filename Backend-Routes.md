## HTML
* `GET/ StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns user information regarding likes, followers, following, total photos, etc.
* `SHOW /api/users` - renders show page
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `photos`
* `GET /api/photos` - returns relevant photos (filtered by data/params)
* `GET /api/photos/:id` - returns photos
* `POST /api/photos` - creates a photos
* `PATCH /api/photos/:id` - edit a photos
* `DELETE /api/photos/:id` - remove a photos

### `likes`
* `POST /api/photos/:photo_id/likes` - like a photos
* `DELETE /api/photos/:photo_id/likes` - unlike a photos

### `follows`
* `POST /api/users/:user_id/follows` - follows a user
* `DELETE /api/users/:user_id/follows` - unfollows a user
