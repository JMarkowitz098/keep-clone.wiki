```js
{
  entities: {
      users: {
          1: {
            id: 1,
            username: "user one",
            email: "user_one@gmail.com",
            note_ids: [1]
          },
          2: {
            id: 2,
            username: "user two",
            email: "user_two@gmail.com",
            note_ids: [2]
          }
      },
      notes: {
          1: {
            id: 1,
            title: "Note one",
            body: "body one",
            color: "red",
            done: false,
            author_id: 1,
            tag_ids: [1,2]
          },
          2: {
            id: 2,
            title: "Note two",
            body: "body two",
            color: "blue",
            done: false,
            author_id: 2,
            tag_ids: []
          }
      },
      tags: {
          1: {
              id: 1,
              name: "tag_one",
              note_ids: [1]
          },
          2: {
              id: 2,
              name: "tag_twi",
              note_ids: [1]
          }
      }
  },
  ui: {
    loading: true / false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 25 }
}
```