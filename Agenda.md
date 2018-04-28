The User agenda is maps each unique user to their Friday agenda based on their preferences.
Each Friday at 01:00 PST/PDT the system via chron job collects related restaurants from their area and then notifies the user via email that they have a FridayHero plan.

## Process Architecture

![](https://raw.githubusercontent.com/charmingcapybaras/charmingcapybaras/master/documentation/FridayHero%20Agenda%20Process.jpg)

ACTORS
- USER
- SYSTEM

Every Friday at 01:00 PST/PDT the Chron job queries the queued users.
Each user is matched up to there agenda information by 

* [google](https://developers.google.com/maps/documentation/geocoding/get-api-key) Geo api
* [google](https://developers.google.com/places/) Places API
* [DarkSky API](https://darksky.net/dev) (Weather)

The returned results are added as an AGENDA into the USER AGENDA record
Successful completion of the AGENDA creation submits to the NOTIFICATION api resulting in an email notification sent to the USER

### Current USER Signup

The USER clicks on the signup button and is returned the start of the user registration. The user is prompted to fill out the relevant information and a their account is created.

The SYSTEM creates the USER by hashing the password and checking that there email address is unique.

* The SYSTEM makes request to the google geocode api to attain the users lat and lng coordinates based on their address
* Then the SYSTEM hashes the users password
* Then USER is created in the system (good place for a future notification)


### Future State

The user will receive a notification that they have signed up along with a link back to cancel their account.

The user will be able to update their profile.


