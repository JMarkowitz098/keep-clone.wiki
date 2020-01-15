```js
{
  entities: {
      users: {
          1: {
            id: 1,
            username: "user one",
            email: "user_one@gmail.com"
          },
          2: {
            id: 2,
            username: "user two",
            email: "user_two@gmail.com"
          }
      },
      notes: {
          1: {
            id: 1,
            title: "Note one",
            body: "body one",
            color: "red",
            position: 1,
            done: false,
            author_id: 1,
            tag_ids: [1,2]
          },
          2: {
            id: 2,
            title: "Note two",
            body: "body two",
            color: "blue",
            position: 2,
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
              name: "tag_two",
              note_ids: [1]
          }
      }
  },
  ui: {
    modal: {
      modal: show,
      note: id: 17,
      title: "",
      body: "account: gogome! pw: greenrock",
      position: 3,
      color: "yellow",
      author_id: 13,
    }
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 25 }
}
```