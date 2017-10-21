### Features

1. Google Maps API: Ability to use map
* Getting map through AJAX call
* Find out if Google API is AJAX
* Take address 
* Display or mark location
* Set the radius to 1 miles
2. Crime API
* Get crime location 
* Location Chicago
3. Display crime on map
4. User input box

## Application’s concept
This web application receives an address in Chicago from the user and searches for crime incidents within a 50 meters radius and marks them on the map. It also lists all the crime incidents in the area and saves previous searches.

## The motivation

## Design process
* Project initial design - wireframe
* Setup project management and assign tasks using Trello and Google Docs
* Setup team communication via Slack
* Setup project repo using GitHub
* Initial HTML and CSS - frontend
* Work on Crime API - JS
* Work on Google Maps API - JS
* Work on Firebase - backend
* Integrate codes
* Add extra features - JS
* Improve layout and style - HTML and CSS
* clean up code
* Deploy to GitHub pages
* Adding a comprehensive README file
* Document the project using GitHub Wiki

## User Experience 

1. Type in location

2. Maps shows up
Map will show data points of options user chose

3. Click on data points for details 

4. List also shows up with all data points 

5. List shows up with our Firebase data (Previous search by area, ...)

* The user is only able to see results from Chicago

## Technologies Used

* HTML
* CSS
	* Reset CSS
	* Materialize framework
	* Responsive design
	* Modals for crime list and search history
* Firebase
	* search history
* JS
	* Moment.js
* Google Maps API
	* Autocomplete
	* Marker
	* Zoom in map after search
	* Map centering after search
	* Information windows by hovering
	* Geocoding-converting address to coordinates
* Crime API
	* Limiting results to 50m radius
* User Interface Animations
* Command Line Interface 

## Directions for future development
* Add other APIs
* Hide API key
* Modal alert if address is not valid
* Incorporate hotel, Airbnb or similar APIs
* Highlight marker on the map when clicking on the event in the table
* Clean up previous search spacing 
* Data validation backend - prevent spoofing
* Restrict year on crime API - give option to user
* When a user clicks a previous location, it automatically searches for that address
* Additional frontend data validation besides Google
* Custom marker images with different colors