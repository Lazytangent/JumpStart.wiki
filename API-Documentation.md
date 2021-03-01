Jumpstart's API is organized around ReST. Our API has predictable resource oriented URLs, accepts JSON-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes and verbs.

API routes are not user-facing and should only be used by developers.

## Session Routes

### `GET /api/auth`

Returns the user object found on the request that matched the token on the request, if any.

### `POST /api/auth/login`

Returns the user object that has matching credentials to the credentials sent to the server, if any.

### `GET /api/auth/logout`

Returns a message of `'User logged out'` upon logging the current user out.

### `POST /api/auth/signup`

Returns the user object if the credentials sent met the requirements and the server was able to create the new account.

### `GET /api/auth/unauthorized`

Returns JSON denoting that authentication has failed with a status code of 401.

```json
{
  "errors": [
    "Unauthorized"
  ]
}
```

## Project Routes

### `GET /api/projects/all`

Returns all the projects

### `GET /api/projects/<int:project_id>`

Returns the project that matches the `project_id`

### `GET /api/projects/homepage/<string:optional_parameter>`

Returns the first three projects that match the parameter for a query

### `GET /api/projects/homepage/<int:user_id>`

Returns the first three projects that match the User's location

### `GET /api/projects/discoverpage/<string:optional_parameter>`

Returns the full list of projects that match the parameter for a query

### `GET /api/projects/discoverpage/<int:user_id>`

Returns the full list of projects that match the User's location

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
