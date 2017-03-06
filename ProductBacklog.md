## Requirements

**Part 1: Users**
Mei is a young professional who commutes nearly every day.  Mei is most likely in-between the ages of 25 and 40 and a resident of a large metropolitan area.  Most importantly, Mei is an owner of an electric powered zero emission vehicle.  Since Mei owns an electric car, she most likely comes from a family of some means.  As an upper class city dweller, Mei is very connected with technology and the latest trends, meaning that she most likely has an in depth working knowledge of her smartphone and applications.  As a result, Mei will most likely have moderately high standards as to the usability and interactivity of the app.

**Part 2: Scenarios**
Mei is travelling in an unfamiliar part of the city and requires directions to the nearest charging station.
Mei’s local charging station is closed and she needs to find the next available one.
Mei has the location of her favorite charging station saved and wants to share it.
Mei needs to contact her favorite charging station with an inquiry.  

**Part 3: VORD**

Viewpoint identification – Viewpoints, services and constraints
* Get location
* View surrounding charging stations
* Find route to charging station
* Add charging station to favorites list
* Access availability/other info of charging stations

Viewpoint structuring
      User
          * Control input 
          * Find location
          * Find charging station
          * Find route
          * Find contact information
     Data input
          * Geographic location
          * Station geographic location
          * Request for contact info
Reference: User
* Attributes: Geographic location, favorite stations
* Events: Load location, search for stations, select station, display favorite stations
* Services: Route to station, display station info, display favorite stations 
* Sub VPs: none

Reference: Route to station 
* Rationale: This service finds a path to a selected station 
* Specification: This is performed upon selecting the route option from a selected station
* VPs: User
* Non Functional requirements: Load route in as little time as possible

Reference: Display station info 
* Rationale: Display info for user to view
* Specification: This action is performed when a station is selected. From here the user can find a route to selected station
* VPs: User
* Non Functional requirements: Load station info in as little time as possible

Reference: Display favorite stations 
* Rationale: This action brings a list of favorited stations from a user made list
* Specification: This action is performed when a user taps and selects the favorite station button
* VPs: User
* Non Functional requirements: Show all favorite stations in order of how many times they routed to it

Viewpoint system mapping
User
Route to station
Display station info
Display favorite stations 



https://docs.google.com/spreadsheets/d/1SCs8RCbIe9i-7ySCI_qmjqvBm7kdSEiUsVgoUM3a5AQ/edit?ts=58bca371#gid=0