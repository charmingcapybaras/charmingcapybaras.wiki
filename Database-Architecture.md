FridayHero current schema is not full utilized however it is stubbed out for future development.

## Consisting of two collections connected by the user_id.

![](https://github.com/charmingcapybaras/charmingcapybaras/blob/master/documentation/fridayHero_database_design.png)


**User**

Handles the main usr setup without any personally identifiable information to be in compliance with the future state of [GDPR](https://www.eugdpr.org/). While this application is not set yet to be distributed overseas it is accessible gloabally without any localization restrictions.

**Agenda**

Currently Agenda holds the majority of the users information. The information needed for each query to get the agenda and then the Agendas array that holds there past Agendas.
