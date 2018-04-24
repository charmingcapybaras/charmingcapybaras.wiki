The User agenda is created by mapping the user to there Friday agenda based on there preferences the system will collect related restaurants from their area each Friday and then present those to them on there Agenda Page.

![](https://raw.githubusercontent.com/charmingcapybaras/charmingcapybaras/master/documentation/FridayHero%20Agenda%20Process.jpg)

* google places api
* google geocode api
* darksky api (weather)

### Current State

The user clicks on the signup button and is returned the start of the user registration. The user is prompted to fill out the relevant information and a their account is created.

The system creates the user by hashing the password and checking that there email address is unique.

* The system makes request to the google geocode api to attain the users lat and lng coordinates based on their address
* Then the system hashes the users password
* Then user is created in the system (good place for a future notification)


### Future State

The user will receive a notification that they have signed up along with a link back to cancel there account.

The user will be able to update there profile.


