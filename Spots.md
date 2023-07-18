**Get All Spots** 

Route: "/"

As an unregistered user - 
* See all Spots w/ Preview Image, City, State, Cost, Rating

As a registered user -
* same


***
**Get Spot by ID**

Route: "/spots/:spotId

As an unregistered user - 
* See spot with Name, City, State, Host, Reviews w/ first name, date, review
* Reserve Box - redirects to Log In Page
* Post a Review Button is hidden

As an registered user -
* Same
* Reserve Box when clicked a pop up says "Feature Coming Soon..."
* Post a Review Button is accessible

***
**Create a Spot**

Route: /spots/new
Method: POST

* Accessed next to user drop down

As an unregistered user - 
* hidden

As a registered user - 
* Send me to create a spot form
 - Valid Data: Redirects to spot page
 - Invalid Data: Shows errors

**Edit a Spot**

Route: /spots/:spotId
Method: PUT

As an unregistered user - 
* hidden

As a registered user - 
* Accessed through user dropdown "Manage Spots"
* "Manage Spots" redirects to "Manage Your Spots" Page that shows only user's bookings
* Update Tab available to edit a spot
* Redirects to Update Page
* Redirects to Page/:pageId after submission

**Delete a Spot**

Route: /spots/:spotId
Method: DELETE

*Accessed through manage spots
*Delete button next to update
*Confirmation Pop Up Page
*After Delete, returns to Manage Spot
