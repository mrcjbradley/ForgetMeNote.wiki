``` javascript 

{ 
   entities: {
      notes: {
         byId: { 
            1: {
               id: 1,
               title: 'To Be or Not To Be',
               content: {  /*format tk pending api requirements*/ },
               author_id: 1,
               reminder_id: 3,
               notebook_id: 1,
               created_at: '2018-08-01 01:02:35 UTC',
               updated_at: '2019-04-01 01:02:35 UTC',
               deleted_at: null,
               fav: true,
               tag_ids: [1, 2, 6],
               size: 1, // in kb
            },
            2: {
               id: 2,
               title: 'Though this be madness, yet there is method in\'t.',
               content: { /* format tk pending api requirements*/ }, 
               author_id: 1,
               reminder_id: null,
               notebook_id: 3,
               created_at: '2016-12-14 01:32:31 UTC',
               updated_at: '2019-04-02 11:12:35 UTC',
               deleted_at: null,
               fav: true,
               tag_ids: [1],
               size: 5, // in kb
            }, 
            3: {
               id: 3,
               title: 'Brevity is the soul of wit.',
               content: { /* format tk pending api requirements*/ }, 
               author_id: 1,
               reminder_id: 4,
               notebook_id: 1,
               created_at: '2018-10-31 23:52:41 UTC',
               updated_at: '2019-03-28 13:02:35 UTC',
               deleted_at: '2019-03-30 00:21:02 UTC',
               fav: false,
               tag_ids: [6],
               size: 0.5, // in kb
            },
            4: {
               id: 4,
               title: 'Title your note', // default title
               content: { /* format tk pending api requirements*/ }, 
               author_id: 1,
               reminder_id: null,
               notebook_id: 1,
               created_at: '2018-10-31 23:52:41 UTC',
               updated_at: '2019-03-28 13:02:35 UTC',
               deleted_at: '2019-03-30 00:21:02 UTC',
               fav: false,
               tag_ids: [6],
               size: 0.5, // in kb
            },

            ...

         },
         allNotes: [1,2,3,4, ...],
         // favNotes: [2, ...], 
         // trashNotes: [3,4, ...],
         // reminderNotes: [1, 3, ...] 
      },
      notebooks: {
         byId: {
            1: { 
               id: 1,
               title: 'Your First Notebook', // created with every new account
               notes: [1,2, ...],
               fav: true
            },
            2: { 
               id: 2,
               title: 'Fishmongers', 
               notes: [6, ...],
               fav: true
            },
            3: { 
               id: 3,
               title: 'Complex Family Trees', 
               notes: [8,12, ...],
               fav: true
            },

            ...

         },
         allNoteBooks: [1, 2, 3, ...],
         // favNoteBooks: [1, 3]
      },
      tags: {
         byId: {
            1: { 
               id: 1,
               title: 'words! words! words!', 
               notes: [1, ...],
               fav: true
            },
            2: { 
               id: 2,
               title: 'soliloquy', 
               notes: [1, 2, 6, ...],
               fav: true
            },
            3: { 
               id: 3,
               title: 'bad places to hide', 
               notes: [12, 32, ...],
               fav: true
            },

            ...
         },
         allTags: [1, 2, 3, ...],
         // favTags: [1, 3]
      },
      reminders: {
         byId: {
            1: {
               //tk
            },

            ...
         },
         allReminders: [1,2, ...]
      }
   },
   ui: {
      loading: false,
      modal: { /* modal-container-specific props */ }, // for multi purpose presentational component
      editorPreferences: { /* format tk pending api requirements*/ }, 
      recentSearches: ["regicide", "for remembrance"], // pending search feature
      
   },
   session: {
      current_user: {
         id: 1,
         name: 'Hamlet Prince O\'Denmark',
         email: 'alas-pooryorik@infi.net.jest'
         image_url: 'https://i.ytimg.com/vi/mcPDuvJdK2g/hqdefault.jpg'
      },
      defaultNotebookId: 1,
      // recentNotes: [1,2, ...] // maybe
      
   },
   errors: {
      sessionErrors: [],
      noteErrors: [],
      notebookErrors: [],
      tagErrors: [],
      reminderErrors: [], // pending reminder feature
      searchErrors: [] // pending search feature
   },
   

}

```

