# MVP: Minimum Viable Product

## 1. Users
* Users can sign up, log in, and log out.
* Users can use a demo log in to try the site.
* Logged out users only have access to the landing page.

## 2. Pins - CRUD
* Logged in users can create, view, update, and delete pins.
* Pins are edited and deleted. Once a pin is created, the image can not be changed. The title, description, and website link are editable.

## 3. Boards - CRUD
* Logged in users can create, view, update, and delete their own board (board name).
* Boards update and delete can be done on the "Saved" section of the user profile. 

## 4. Pinning to a Board - Create and Delete
* Logged in users can add pins to a board and remove pins from a board. Pins can be added to multiple boards and are not unique or limited to one board. This is done via the pin page (/pins/:pin_id).
* If the pin removed belongs to the user, it will not be deleted, instead it will remain in the "Created" Section of a users profile. The pin can be deleted via pin page edit button (ellipsis).


# Full Features

## 5. Comments - CRUD
* Logged in users can create, view, update, and delete comments on pins, including their own pins. 

## 6. Follows - Create and Delete
* Logged in users can follow and unfollow other users. 


# Bonus Features

## 7. Search
* Logged in users can type into a search bar to find pins (search includes title and description)

## 7. User Settings
* Logged in users can modify their profile photo, bio, and site.
