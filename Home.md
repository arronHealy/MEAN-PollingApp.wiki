# MEAN Stack Polling App 3rd Year Data Representation & Querying 

## Models
* Poll
* PollOptions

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
Create poll component contains a form that builds a Poll text input for polls question and text area for poll answer option.

Add poll option Button - Enter poll answer option click button and answer added to list of poll answers. 

Each poll answer option has button to delete option if necessary or edit an answer by entering text in text area and hit edit button.

Submit poll Button - Once your poll is ready hit submit poll button uses HTTP POST function to store poll in Mongo DB.

## List Polls Component
