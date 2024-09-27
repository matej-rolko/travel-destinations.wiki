# Travel destinations

To learn about NodeJs/Express, MongoDb and building a frontend with javascript, we will work on a domain about travel destinations, consider it a log of your previous visited vacations.  

The project must be handed in as a zip file, but leave out the 'node_modules' folder.
You are expected to work together using Git from the Development Environments class.  

Backend 
We expect you to save relevant information about travel destinations in a mongo database with eg. Title, Date (from and to), description, location, country, picture.

The backend should be developed using the subjects from our classes about NodeJs, Express and MongoDb. The backend must be an api that sends data to the frontend using JSON.  

CRUD operations following REST principles for the travel destinations, using mongoose to model the data including mongoose validation for the data model. 

The backend should have basic error handling eg. it should not be possible to save a travel destination without a title. 

Only authenticated users should be able to delete a travel destination.
 

Frontend 
The frontend should only use standard html, css and javascript.
1 page for creating a new travel destination, with multiple input fields corresponding to the desired data model, and validation you find suitable. 

1 page for showing existing travel destinations

An example of an early version of some of the design in: [Figma](https://www.figma.com/file/K9wkvjroR1bjbHpIatflY5/OLA-3%3A-Travel-Destinations-(Part-1)?type=design&node-id=0%3A1&mode=design&t=oap8lE7rJsrbS6m0-1)
The ability to login
The ability to update existing destinations
Use the same layout as creation, but with pre-filled information from the entity we want to edit.
The ability to delete a destination
Only show the delete button for authorized/logged in users
Add a confirmation dialog for deletion.
The Frontend should be able to dynamically update/sync the UI after deletion.
i.e. No refreshes to update/reload the data.
 
Hand in 
The project must be handed in as a zip file, but leave out the 'node_modules' folder.

We would like to receive your hand in of your codebase in the following way: 

Go to the GitHub repository you would like to hand in. 

Click the button “Code” and click “Download Zip”.

In moodle, upload the Zip file with the codebase.
