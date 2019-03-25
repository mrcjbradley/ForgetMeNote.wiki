<!-- https://www.evernote.com/Home.action?_sourcePage=kW_hdsFRtELiMUD9T65RG_YvRLZ-1eYO3fqfqRu0fynRL_1nukNa4gH1t86pc1SP&__fp=8axNVbypTM83yWPvuidLz-TPR6I9Jhx8&hpts=1553443012193&showSwitchService=true&usernameImmutable=false&login=&login=Sign+in&login=true&hptsh=K9V9n%2B5LQituTw%2FzeQkkPbJr5uA%3D -->

## Frontend Routes
_Front end routes pointing to the `<Splash />` component and its subcomponents will be redirected to the `<Home />` component when `state.session.currentUser` is defined._

* `/` 
   * `<Splash />`
* `/Registration`
   * `<SessionForm formAction={createUser} />` 
* `/Login`
   * `<SessionForm formAction={fetchUser} />` <!-- the form's 'continue' button should reveal password field on first click and dispatch thunk action secon click -->
   <!-- password field being revealed checks validity of email -->
_Front end routes pointing to the `<Home />` component and its subcomponents will be redirected to the `<Splash />` component when `state.session.currentUser` is undefined._
* `/Home`
* `/Home&n=:noteId&t=:tagId&nb=:noteBookId`
   * `<Sidebar />`
   * `<NoteIndex />`
   * `<NoteDetail />`
* `/Home/search`
   * `<Sidebar />`
   * `<NoteSearch />`
* `/Home/search&xb=:noteBookId&x=:searchQuery`
   * `<Sidebar />`
   * `<NoteSearch />`
   * `<NoteIndex />`
   * `<NoteDetail />`

    


## All Components
* `<Root />`
   * `<App />`
      * `<Splash />`
         * `<SessionForm />` <!-- Connected with appropriate props for login vs. register -->
         * `<SplashNav />`
            * `<SplashNavItem />`
            * `<SplashNavSubItem />`
         * `<SessionNav />`
         * `<SplashBody />`
         * `<Footer>`
      * `<Home />`
         * `<ModalContainer />` <!-- Modal Object in State should have Display Boolean and Content Key -->
         * `<Sidebar />`
            * `<SidebarActionNav />`
            * `<SidebarEntityNav/>`
         * `<ShortcutIndex />`
            * `<ShortcutIndexItem />`
         * `<NoteIndex />`
            * `<NotebookDetailHeader />` <!--if notebook is selected -->
            * `<NoteIndexOptions />`
            * `<NoteIdexItem />`
         * `<NoteDetail />`
            * `<QuickActionNav />`
            * `<QuickSortNav />`
            * `<EditorToolBar />`
            * `<NoteTitle />`
            * `<NoteBody />`
         * `<NotebookIndex/>`
            * `<NotebookSearch />`
            * `<NotebookIndexItem />`
            * `<TrashDetail />`
         * `<TagIndex />`
            * `<TagSearch />`
            * `<TagIndexItem />` <!-- should tags be organized under keys of first letter in store? -->
        * `<NoteSearch />`

      

<!--     
**After Successful Login—Notes Index:**
#n=979d8695-380a-441b-88db-dc67ff0a8b00
&s=s702
&ses=4
&sh=2
&sds=5

**After clicking into edit note (NO CHANGE):**
#n=979d8695-380a-441b-88db-dc67ff0a8b00
&s=s702
&ses=4
&sh=2
&sds=5

**After clicking NotesIndex on Sidebar (NO CHANGE):**
#n=979d8695-380a-441b-88db-dc67ff0a8b00
&s=s702
&ses=4
&sh=2
&sds=5

**NotebookIndex (NO CHANGE)**
#n=979d8695-380a-441b-88db-dc67ff0a8b00
&s=s702
&ses=4
&sh=2
&sds=5

**Notebook Detail**
#n=979d8695-380a-441b-88db-dc67ff0a8b00
&s=s702
&b=0296ce5f-764e-453c-ae82-ce228924699f
&ses=4
&sh=1
&sds=5

**Moved current note to notebook not viewed (note still displays even though notebookdetail is empty) no change from when the note was in the notebook**
#n=979d8695-380a-441b-88db-dc67ff0a8b00
&s=s702
&b=0296ce5f-764e-453c-ae82-ce228924699f
&ses=4
&sh=1
&sds=5

**viewing same note in notebook that it was moved to**
#n=979d8695-380a-441b-88db-dc67ff0a8b00
&s=s702
&b=2d1f132f-163a-4f5e-93c3-93a5c52e36dd
&ses=4
&sh=1
&sds=5

**Trash**
#n=b89717cc-fe52-404c-881a-e3590fbb0569
&s=s702
&ses=4
&sh=4
&sds=5

**ShortcutIndex**
#n=979d8695-380a-441b-88db-dc67ff0a8b00
&s=s702
&ses=4
&sh=2
&sds=5

**Selected tag to filter by--back in notes index**
#n=979d8695-380a-441b-88db-dc67ff0a8b00
&s=s702
&t=70af13e6-a806-424e-b8d0-11eb2476dd56
&ses=4
&sh=3
&sds=5

**Selected Search in all notebooks from ActionNav**
#n=979d8695-380a-441b-88db-dc67ff0a8b00
&s=s702
&ses=2
&sh=5
&sds=4&

**search in specific notebook**
#n=979d8695-380a-441b-88db-dc67ff0a8b00
&s=s702
&ses=1
&sh=5
&sds=5
&x=
&xb=2d1f132f-163a-4f5e-93c3-93a5c52e36dd&

**entered text into searchbar**
#n=979d8695-380a-441b-88db-dc67ff0a8b00
&s=s702
&ses=1
&sh=5
&sds=5
&x=
&xb=2d1f132f-163a-4f5e-93c3-93a5c52e36dd&

**submited search**
#ses=1
&sh=5
&sds=5
&x=test
&xb=2d1f132f-163a-4f5e-93c3-93a5c52e36dd&

**selected different notebook in same search results**
#ses=1
&sh=5
&sds=5
&x=test
&xb=0296ce5f-764e-453c-ae82-ce228924699f&

**selected all notebooks in same search results**
#ses=1
&sh=5
&sds=5
&x=test&

**new note from notes indx**
#ses=4
&sh=2
&sds=2& -->
