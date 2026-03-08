# Firebase Organization
***
Events

- Event ID
  - Name of Event
  -  Organizer ID
  - Description 
  -  Event start time
  -  Event Location
  - Registration [Start, End]
  -  Capacity (optional)
  - Waiting List
    - Entrant ID
  - Registered List
    - Entrant ID

Entrants

- Entrant ID
  - Name
  - Email
  - Phone Number
  - Events joined
  - Notification Preference
  - Notification


**(TODO) Add notification logs, images, etc **


# Code Organization Plan 
***
Main
- database (Modify firestore code)
- UI
  - fragments
  - activity
  - adapters
- model
  - events
  - profiles
    - organizer
    - admin

