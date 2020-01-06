# Backend Routes

## users
* `GET /api/users` - gets user information
* `POST /api/users` - signs up new user

## session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## projects
* `GET /api/projects` - gets relevant recipe
* `GET /api/projects/:id` - gets a specific recipe
* `POST /api/projects/` - creates a new recipe
* `PATCH /api/projects/:id` - edits an existing recipe
* `DELETE /api/projects/:id` - removes an existing recipe