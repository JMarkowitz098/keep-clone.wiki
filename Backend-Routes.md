# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of displayed notes
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `notes`
+ `GET /api/notes` - returns notes index for current user
+ `GET /api/notes/:id` - returns note
+ `POST /api/notes` - creates a note
+ `PATCH /api/notes/:id` - edit a note
+ `DELETE /api/notes/:id` - remove a note and also any tag relationships

### `tags`
+ `GET /api/tags` - returns tag index
+ `GET /api/tags/:id` - returns index of notes with relevant tag
+ `POST /api/tags` - creates a tag
+ `PATCH /api/chirps/:id` - edit a tag
+ `DELETE /api/chirps/:id` - remove a tag and any note associations
  
  
**Questions**  
_Which routes create relationships between tags and notes?_
