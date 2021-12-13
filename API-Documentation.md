## Users and Session
`POST /api/users`
* Signs up a user with username, email, and password saved as hash

`GET /api/sessions`
* Restores current user session through cookie parsing

`DELETE /api/sessions`
* Clears cookie thus logging current user out

## Notes
`POST /api/notes`
* Creates a new note for current user

`GET /api/notes`
* Returns a collection of all notes associated with current user

`GET /api/notes/:id`
* Returns a single note for viewing and editing

`PUT /api/notes/:id`
* Updates the properties of a single note given user input

`DELETE /api/notes/:id`
* Deletes a single note given user input

## Notebooks
`POST /api/notebooks`
* Creates a new notebook for current user

`GET /api/notebooks`
* Returns all notebooks associated with current user for viewing

`GET /api/notebooks`
* Returns a single notebook for viewing and editing

`PUT /api/notebooks/:id`
* Updates the properties of a single notebook given user input

`DELETE /api/notebooks/:id`
* Deletes a single notebook and all associated notes given user input