# MEAN Stack Polling App 3rd Year Data Representation & Querying 

## Models
* Poll
* PollOptions

## Services
* Poll Service

## Poll Service
* Poll service handles all CRUD operations. Create, Read, Update & Delete of Polls to MongoDB.

* CREATE - Takes Poll from Create Poll Component and uses POST method to pass to DB.

* READ - Passes Polls from DB to List Poll Component uses GET method to retrieve polls.

* UPDATE - List Poll Component has Edit Poll & Submit Poll options both use PUT method to update Polls in DB.

* DELETE - List Poll Component has Delete Poll option passes Poll by Id to DB for DELETE.

## Components:
1. Header Component
2. Home Component
3. Create-Poll Component
4. List-Poll Component
5. Edit-Poll Component

## Header Component
Header component used across all pages contains angular routing links to Home, Create and List Poll Components

## Home Component
Home component used for default loaded page mainly used for styling and routing

## Create-Poll Component
* Create poll component contains a form that builds a Poll text input for polls question and text area for poll answer option.

* Add poll option Button - Enter poll answer option click button and answer added to list of poll answers. 

* Each poll answer option has button to delete option if necessary or edit an answer by entering text in text area and hit edit button.

* Submit poll Button - Once your poll is ready hit submit poll button uses HTTP POST function to store poll in Mongo DB.

## List Polls Component
* List Polls component contains list of polls from database using HTTP GET method and stores them in Poll model array. 

* Each Poll is listed in expansion panels and expanding those panels reveals poll options and buttons for voting on poll.

* Poll Radio Buttons - Each poll answer option has associated radio button selecting radio buttons sets vote in background.

* Submit vote Button - takes radio button selected and passes poll, poll id & selected vote index to Poll Service for submit/Edit poll vote.

* Edit Poll Button - Routes to Edit Poll Component loads selected Poll to Edit

* Delete Poll Button - takes Poll & Poll id and passes to Poll Service for Delete

## Edit Poll Component
* Edit Poll Component loaded from list polls edit button.

* Loads selected poll into component for editing. loads polls question in question input & loads list of poll options for edit delete.

* Each poll option has edit & delete button for use before submit of new poll.

* Add Poll option Button - add extra poll options if necessary to poll.

* Save new Poll Button -  Once poll edits complete use HTTP PUT method passes to poll service.