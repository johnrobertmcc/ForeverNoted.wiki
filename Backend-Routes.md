## users
* GET /api/users - displays information of the users (index)
* GET /api/users/:id - displays information of the specified user
* POST /api/users - sign up

## session
* POST /api/session - login
* DELETE /api/session - logout

## notes
* POST /api/notes - creates a new note
* GET /api/notes - creates a new note
* GET /api/notes/:id - retrieves specified note
* DELETE /api/notes/:id - removes specified note
* PATCH /api/notes/:id - updates specific note

## notebooks
* POST /api/notebooks - creates a new notebook on the notebook index
* GET /api/notebooks/:id - retrieves information about the notebook
* GET /api/notebooks/:notebook_id/notes
* DELETE /api/notebooks/:id - deletes the specific notebook (and all notes within)
* PATCH /api/notebooks/:id - updates the notebook


## tags
* POST /api/tags/:note_id/ - makes a new tag for the specified note
* DELETE /api/tags/:note_id/ - removes the tag fromt he specified note
* GET /api/tags/:note_id/ - retrieves the title of the note

