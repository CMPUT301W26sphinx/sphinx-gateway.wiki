# Firebase Organization
***
Events

- EventID
  - EventName
  -  OrganizerID
  - Description 
  -  EventStartTime
  -  EventLocation
  - Registration -> [Start, End]
  -  Capacity -> (optional)
  - EntrantList
    - EntrantID
      - Status -> (1-Waitlist, 2-Invited, 3-Registerd, 4-Cancelled/Rejected)
      - DeviceLocation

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

