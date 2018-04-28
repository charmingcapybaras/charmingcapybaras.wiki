Notifications are processed and sent via email to individual users every Friday at 1:00 AM PST/PDT by use of a Cron scheduler. The notification alerts the user of a new weekly agenda.

![](https://github.com/charmingcapybaras/charmingcapybaras/blob/master/documentation/FridayHero-Notification.png)

## Node Modules

Notifications use [nodemailer](https://www.npmjs.com/package/nodemailer), an npm module for sending emails. 

## Process

### Current State
When the Cron scheduler awakens, it executes a function which queries the database and pulls the "email" field from each user record. Next, the function sends a personalized email alerting each user of their weekly agenda. 

### Future State
* The email notification will include a link to the FridayHero website where they can sign in and view their agenda
* Notifications will include the weather forecast for the current Friday.
* Incorporate password recovery