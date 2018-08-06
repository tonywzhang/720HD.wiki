## HTML
* `GET/ StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns user information regarding likes, followers, following, total photos, etc.
* `POST /api/users` - sign up

### `session`
* `POST /api/session - log in
* `DELETE /api/session - log out

### `galleries`
* `GET /api/galleries` - returns relevant galleries (filtered by data/params)
* `GET /api/galleries/:id` - returns gallery
* `POST /api/galleries` - creates a gallery
* `PATCH /api/galleries/:id` - edit a gallery
* `DELETE /api/galleries/:id` - remove a chirp

### `photos`
* `GET /api/photos` - returns relevant photos (filtered by data/params)
* `GET /api/photos/:id` - returns photos
* `POST /api/photos` - creates a photos
* `PATCH /api/photos/:id` - edit a photos
* `DELETE /api/photos/:id` - remove a photos

### `likes`
* POST /api/photos/:photo_id/likes - like a photos
* DELETE /api/photos/:photo_id/likes - unlike a photos

