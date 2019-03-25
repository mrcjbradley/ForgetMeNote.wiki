## HTML
* `GET /` `StaticPagesController#root`
## API EndPoints

### users
* `GET /api/user/:email` — custom route for validating username during login
* `POST /api/users` — register
### session
* `POST /api/session` — login
* `DELETE /api/session` — logout
### notes
* `GET /api/notes` — returns all notes with any filters passed in through url params applied 
* `GET /api/notes/:id` — returns a note
* `POST /api/notes` — creates a note
* `PATCH /api/notes/:id` – edits a note
* `DELETE /api/notes/:id` — deletes a note
### notebooks
* `GET /api/notebooks` — returns all notebooks 
* `GET /api/notebooks/:id` — returns a notebook
* `POST /api/notebooks` — creates a notebook
* `PATCH /api/notebooks/:id` – edits a notebook
* `DELETE /api/notebooks/:id` — deletes a notebook
### tags
* `GET /api/tags` — returns all tags 
* `GET /api/tags/:id` — returns a tag
* `POST /api/tags` — creates a tag
* `PATCH /api/tags/:id` – edits a tag
* `DELETE /api/tags/:id` — deletes a tag
### reminders
* `GET /api/reminders` — returns all reminders 
* `GET /api/reminders/:id` — returns a reminder
* `POST /api/reminders` — creates a reminder
* `PATCH /api/reminders/:id` – edits a reminder
* `DELETE /api/reminders/:id` — deletes a reminder
### taggings
* `POST /api/taggings` — creates a tagging
* `DELETE /api/taggings/:id` — deletes a tagging


