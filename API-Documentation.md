# API-Routes

This web app uses the following API routes to dynamically update the page.

## `/api/auth`

This route takes log in information and signs the user in and logs them out.

* `GET /api/auth/` Authenticate user
* `POST /api/auth/login` Login user
* `GET /api/auth/logout` Logout user
* `POST /api/auth/signup` Signup new user

** `/api/projects`

* `GET /api/projects` Get all projects
* `POST /api/projects` Create a new project
* `GET /api/projects/<id>` Query for a single project by its id
* `PUT /api/projects/<id>` Update a project by its id
* `DELETE /api/projects/<id>` Delete a project by its id

* `GET /api/projects/<id>/comments` Get all comments related to a project
* `POST /api/projects/<id>/comments` Create new comment related to a project

** `/api/comments`

* `PUT /api/comments/<id>` Updates a comment by its ID
* `DELETE /api/comments/<id>` Deletes a comment by its ID



