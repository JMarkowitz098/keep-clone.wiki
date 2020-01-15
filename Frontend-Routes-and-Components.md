## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `ModalContainer`
    + `GreetingContainer`
    + `Sidebar`
    + `NotesIndexContainer`
    + `Footer`
    + `LoginFormContainer`
    + `SignupFormContainer`

+ `/`
  + `GreetingContainer`
  + `Sidebar`
+ `/notes
  + `NotesIndex`
  + `NoteIndexItem`
  + `CreateNoteForm`
+ `/notes/:noteId
  + `NoteShowContainer`
  + `EditNoteForm`
  + `Modal`
+ `/login`
  + `LoginFormContainer`
+ `/signup`
  + `SignupFormContainer`
+ `/tags`
  + `TagIndex`
    + `TagIndexItem`
