# Firebase Organization
***
events
- eventID
  - fields:
    - capacity: int
    - description: str
    - eventId: str
    - registrationEndDate: int
    - registrationStartDate: int
    - title: str
    - waitingListCount: int
    - privateEvent: boolean (BRAND NEW!!!)
    - closedEvent: boolean (BRAND NEW!!!)
  - collections:
    - EntrantList
      - entrantID
    - comments
      - commentID
        - text: str
        - timestamp: Timestamp
        - userID: str
        - userName: str
    - organizers
      - userID

users
- userID
  - fields:
    - email: str
    - firstName: str
    - lastName: str
    - notification: str
    - notificationPreference: bool
    - phoneNumber: str?
    - profileID: str (same as userID?)
  - collections:
    - events
      - eventID

logs_notification
- logID
  - EntrantID: str
  - EventID: str
  - Message: str
  - Time: Timestamp

**(TODO) Add images, etc **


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

