Jumpstart's API is organized around ReST. Our API has predictable resource oriented URLs, accepts JSON-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes and verbs.

API routes are not user-facing and should only be used by developers.

## Session Routes

### `GET /api/session`

Returns the user object found on the request that matched the token on the request, if any.

### `POST /api/session`

Returns the user object that has matching credentials to the credentials sent to the server, if any.

### `DELETE /api/session`

Returns a message of `'success'` upon clearing the authentication token.

### `POST /api/users`

Returns the user object if the credentials sent met the requirements and the server was able to create the new account.

### `POST /api/session/demo`

Returns the demo user object

## Project Routes

### `GET /api/projects`

Returns all the projects

### `POST /api/projects`

Returns the new project object

### `GET /api/projects/:projectId`

Returns the project object matching the specified id with its related comments

### `PUT /api/projects/:projectId`

Returns the updated project object matching the specified id

### `DELETE /api/projects/:projectId`

Returns a message of `'success'` upon successful deletion of the drink object and its related comments

## Project Comment Routes

### `POST /api/projects/:projectId/comments`

Returns the new comment object if it passes validation

### `PUT /api/projects/:projectId/comments/:commentId`

Returns the updated comment object if it passes validation

### `DELETE /api/projects/:projectId/comments/:commentId`

Returns a message of `'success'` if the comment was deleted successfully
