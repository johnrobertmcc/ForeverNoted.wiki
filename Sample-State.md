```
entities: {


    users: {

      1: {
        id: 1,
        username: luca_f,
        password_digest: "KKJSHDF786sdfsdf",
        session_token: "1233434536",
        note_id: [1,2],
        notebook_id: [1]
      },
      
    notes: {
      1: {
        id: 1,
        title: "bathe dog",
        body: "cappy needs a bath",
        tag_id: 1,
        date: 1/1/2021,
        tag: true,
      },
      2: {
        id: 2,
        title: "bathe cat",
        body: "maya needs a bath",
        date: 1/1/2021,
        tag: false,
      },
    notebooks: {
      1: {
        id: 1,
        title: "Pet To-Do",
        note_id, [1,2]
      }

    tags: {
       1: {
         note_id: 1,
         color: 'Orange'
          }

      }


}

  ui: {
    loading: true/false,
    darkmode: true/false
  },
  errors: {
    note: ["note cannot have two tags", "note must have a title", "note must have a date"], 
  },

}

```
