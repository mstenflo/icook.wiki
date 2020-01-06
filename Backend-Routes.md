# Backend Routes
## HTML
* `GET /` - `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - gets user information
* `POST /api/users` - signs up new user

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `recipes`
* `GET /api/recipes` - gets relevant recipe
* `GET /api/recipes/:id` - gets a specific recipe
* `POST /api/recipes/` - creates a new recipe
* `PATCH /api/recipes/:id` - edits an existing recipe
* `DELETE /api/recipes/:id` - removes an existing recipe

### `comments`
* `GET /api/comments` - shows all comments for a recipe
* `POST /api/comments/` - creates a new comment
* `PATCH /api/comments/:id` - edits an existing comment
* `DELETE /api/comments/:id` - removes an existing comment