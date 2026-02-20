Deliverables for project part 2. 

# UI
User Interface Mockups of main dialogs with descriptions describing important elements. 

## Entrant
![Entrant Open](https://raw.githubusercontent.com/CMPUT301W26sphinx/sphinx-gateway/main/doc/00-EntrantOpen.PNG)
- Entrant wants to be identified by device, no username and password. When entrant selects user type entrant, the device will be remembered as an entrant, (US 01.07.01). 
- The user wishes to be informed of the rules of the lottery system, rules are summarized and shown to new entrants, (US 01.05.05).

![Entrant Profile](https://raw.githubusercontent.com/CMPUT301W26sphinx/sphinx-gateway/main/doc/01-EntrantProfile.PNG)
- Entrant provides personal information like name, email, phone number, in initial entry when selecting an event (US 01.02.01). 
- Entrant can update information through profile page, (US 01.02.02). 
- Entrant can delete profile through profile page, (US 01.02.04). 
- Entrant receives notification, win/lose, in profile page and directed to invite page (US 01.04.01, US 01.04.02). 
- Entrant can opt out of receiving notifications through profile page, (US 01.04.03).


![Entrant QR](https://raw.githubusercontent.com/CMPUT301W26sphinx/sphinx-gateway/main/doc/02-EntrantQR.PNG)
- Entrant can scan a QR code to open an event details page in the app, (US 01.06.01).

![Entrant Events](https://raw.githubusercontent.com/CMPUT301W26sphinx/sphinx-gateway/main/doc/03-EntrantEvent.PNG)
- Entrant can join or remove themselves from the waiting list for a specific event (US 01.01.01, US 01.01.02).
- Entrant can view events they are on the waiting list for (US 01.01.03), they can see a history of events they were registered for (US 01.02.03). 
- Entrant receives notification for events they are chosen to participate and can accept or decline the invitation (US 01.04.01, US 01.04.02, US 01.05.02, US 01.05.03)
- Entrant can view total entrants on the waiting list on the event details page (US 01.05.04). 
- Entrant can sign up through the event details page (US 01.06.02).

## Organizer
![Organizer Profile](https://raw.githubusercontent.com/CMPUT301W26sphinx/sphinx-gateway/main/doc/00-OrgProfile.PNG)

Log in page for secure access to organization events. 

![Organizer Event Detail](https://raw.githubusercontent.com/CMPUT301W26sphinx/sphinx-gateway/main/doc/01-OrgEventDetail.PNG)
- System samples a specified number of entrants (US 02.05.02), organizer can draw a replacement using this tool (US 02.05.03). Entrants will have another chance to be sampled when another user declines (backend, or organizer submits a new sample request) (US 01.05.01).
- Organizer can view a list of entrants who joined the waiting list (US 02.02.01), a list of entrants chosen to apply (US 02.06.01), a list on entrants who are enrolled (US 02.06.03), and a list of cancelled entrants (US 02.06.02). All in a scrollable interface, listed in respective sections. 
- On map interface, the organizer can see the locations of entrants on the waiting list (US 02.02.02)
- Organizer can send notifications to chosen entrants (US 02.05.01, US 02.07.02), send notifications to waiting list entrants (US 02.07.01), cancelled entrants (US 02.07.03).
- Organizer can export a CSV of the enrolled entrants (US 02.06.05).
- Organizer can press x to remove selected entrants that have not responded to their invite (US 02.06.04)

![Organizer Event Create](https://raw.githubusercontent.com/CMPUT301W26sphinx/sphinx-gateway/main/doc/02-OrgEventCreate.PNG)
- Organizer can use button for generating a unique QR code, which shows as a popup on the screen (US 02.01.01). 
- Organizer can set a registration period by entering start and end dates (US 02.01.04)
- Organizer can enable or disable to geolocation requirement for a specific event using the toggle (US 02.02.03).
- Organizer can limit number of entrants on the waiting list, or leave it blank to keep no limit (US 02.03.01).
- Organizer can upload or remove and update the event poster by adding or pressing x on the attachment. (US 02.04.01, US 02.04.02).

## Admin
![Admin Login](https://raw.githubusercontent.com/CMPUT301W26sphinx/sphinx-gateway/main/doc/00-AdminLogin.PNG)

Secure log in, no creating an admin account. Likely given secure credentials. 

![Admin Browse](https://raw.githubusercontent.com/CMPUT301W26sphinx/sphinx-gateway/main/doc/01-AdminBrowse.PNG)
- Admin can browse images, events, and profiles through specific pages for each navigated through a bottom navigation bar. (US 03.04.01, US 03.05.01, US 03.06.01) Admin can browse notification logs (US 03.08.01).
- Admin can remove any of the above items by clicking an item to view further details about it (US 03.01.01, US 03.02.01, US 03.03.01, US 03.07.01)

![Admin Remove](https://raw.githubusercontent.com/CMPUT301W26sphinx/sphinx-gateway/main/doc/02-AdminRemove.PNG)

# Story Boards
Story Board sequences of using the application with transitions between different states of the UI, including references to specific User Story requirements. 
See grey boxes for descriptions of actions and corresponding requirement on the specified UI page.

## Entrant 
![Entrant Story](https://raw.githubusercontent.com/CMPUT301W26sphinx/sphinx-gateway/main/doc/Entrant-Story.PNG)

## Organizer 
![Organizer Story](https://raw.githubusercontent.com/CMPUT301W26sphinx/sphinx-gateway/main/doc/Org-Story.PNG)

## Admin
![Admin Story](https://raw.githubusercontent.com/CMPUT301W26sphinx/sphinx-gateway/main/doc/Admin-Story.PNG)
