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
      - Status: (1-Waitlist, 2-Invited, 3-Registerd, 4-Cancelled/Rejected)
      - Device Location

Entrants

- Entrant ID
  - Name
  - Email
  - Phone Number (Optional)
  - Events joined/history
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

