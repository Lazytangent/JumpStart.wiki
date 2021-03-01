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

Returns the new project object if the form is valid, otherwise it returns the array of errors

### `PUT /api/projects/:projectId`

Returns the updated project object matching the specified id

### `DELETE /api/projects/:projectId`

Returns a message of `'Delete successful'` upon successful deletion of the project object and its related donations

## Project Donation Routes

### `POST /api/donations`

Returns the new donation object if it passes validation, otherwise it returns the array of errors

### `PUT /api/donations/<int:donation_id>`

Returns the updated donation object matching the specified id

## Image Routes

### `DELETE /api/images/<int:image_id>`

Returns the updated project object after a successful deletion of the image with the specified id
