# User-facing routes

## `/login`
This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`
This page displays a sign up form

* `GET /signup`
* `POST /signup`

## `/`
This page shows the homepage, giving users an idea of what the website is about.

## `/projects`
This page shows all the projects that are posted on the website. 

* `GET /projects`

## `/projects/:id`
This page displays individual projects and its associated comments.
If the logged in user owns the project, the page also displays update and delete button. 
Logged in users can Post comments.

* `GET /projects/:id`


