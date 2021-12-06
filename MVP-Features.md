## Hosted on Heroku
Users may access the site at https://rollformemory.herokuapp.com/

## Users and Sessions
* New users may sign up with a username, email address, and password
  * Upon sign-up, users are redirected to their home page
  * The home page features an empty note that belongs to a generic notebook
* Users may log in with either their username or email address and password
* Users may log out

## Notes
* Logged in users can create a new note through one of several buttons on-screen
* Selecting a note `NavLink` displays the note in the primary display
* Default `null` titles are displayed as "Untitled"
* Default `null` content bodies display a helpful message
  * Would like to implement templates that display on empty body
* Changes to the title are saved when title text field is de-selected
* Changes to the note body are saved with a button
  * Would like to implement keyboard saving if time permits
  * Would like to implement an auto-save feature if time permits
* Logged in users can delete notes through one of several buttons on-screen
* Logged in users can assign notes to existing notebooks

## Notebooks
* Logged in users can create a new notebook through a button in the sidebar
* Selecting a notebook `NavLink` displays for the user all associated notes
* Notebooks must be given a name at creation
* Notes may be renamed through a button in the sidebar
* Users may delete a notebook through a button in the sidebar