```
entities: {


    users: {

      1: {
        id: 1,
        userName: luca_f,
        noteId: [1,2],
        notebookId: [1]
      },
      
    notes: {
      1: {
        id: [1],
        title: "bathe dog",
        body: "cappy needs a bath",
        notebookId: 1,
        tagId: 1,
        date: 1/1/2021,
    
      },
      2: {
        id: [2],
        title: "bathe cat",
        body: "maya needs a bath",
        notebookId: 1,
        date: 1/1/2021,

      },
    notebooks: {
      1: {
        id: 1,
        title: "Pet To-Do",
        noteId, [1,2]
      }

    tags: {
       1: {
         id: 1,
         noteId: 1,
         name: 'Pets",
         noteIds: [1,2]
          }

      }


  ui: {
    loading: true/false,
    darkMode: true/false
  },
  errors: {
    note: ["note must have a title", "note must have a date"], 
  },

}

```
