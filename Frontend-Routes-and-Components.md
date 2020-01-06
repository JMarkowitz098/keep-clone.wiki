## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
  + `NotesIndex`
  + `NoteIndexItem`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/tags`
  + `TagIndex`
    + `TagIndexItem`
+ `/notes/new`
  + `NotesForm`
+ `/notes/:noteId`
  + `NoteShow`
+ `/notes/:noteId/edit`
  + `NoteForm`