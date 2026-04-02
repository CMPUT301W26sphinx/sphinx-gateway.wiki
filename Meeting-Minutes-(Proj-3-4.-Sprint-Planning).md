# April 01, 2026
## TA feedback
- few tests, add database tests
Demo: 
- 1 min for set up, 3 min to present. 
- Run on two machines. 
- Prepare videos of the app for if emulator fails. 
- not everyone needs to speak, TA is okay with it, to save demo quality
- can do a skit to sell the app
- just show a couple highlights. build a story around those, don't just show all the screens. Do show comments (show we got the new US implemented)

## TODO:
- Noah: Done comments. Upcoming: Search bar? Coordinate with Hassan and Ivan. 
- Jaylin: major UI all completed, export csv. Upcoming: Find a way to open the csv. 
- Bryan: Lottery and notification complete. working with Ivan on events. Upcoming: 
- Ivan: coorganizers set up, private event + invite logic. edit registration. Upcoming: complete invite to waitlist for private
- Hammad: showing map is complete. Organizer adapter. Upcoming: add markers, commit map changes branch. 
- Hassan: images functionality. Upcoming: work on compression?
- ALL: address pt 3 feedback (will receive today)

# March 25, 2026
- Jaylin: Working on building the UI pages for view entrant list. Added all new US to proj board. Upcoming: Will finish UI, functionality for the list, and begin working on the entrant history pages, and csv download US. 
- Noah: Implemented adding comments and related ui changes. Upcoming: Will add other comment functions for related US
- Bryan: Worked on notification system and updating plans for how to integrate in the new US. Upcoming: finish notification systems, including related ui, chosen entrant notification, and the adding of replacment applicants
- Ivan: worked on code for private and public events. Upcoming: coorganizer set up
- Hassan: completion of admin work flow, filler for when images are implemented. Upcoming: finish del profile and work on image upload?
- Hammad: Not able to attend, worked on the organizer array adapter for new updates based on demo feedback. upcoming: to be assigned geo location

# March 18, 2026
## Demo Feedback
- Add bottom navigation option for organizer UI, to allow equal accessibility for entrant/organizer tasks/goals
- Add a way to switch between Admin/EntrantOrganizer roles
- Consider using a map for ID's in the db so it is more readable

## TODO:
- ALL: 
   - Pick about 6-7 US each, assign on project board, ideally everything assigned by end of week (All newly released issues are already added to the project board)
   - Begin work on items, to discuss further at next meeting/as work begins

# March 11, 2026
## TA Feedback
- UML is a smaller requirement. 
- Sprint planning, need to submit a link to the wiki
- UI can link to the part 2 (no issues) It's okay to deviate from the diagrams a little bit. Can remove the log in pages
- **2,3,4 deliverables the most important**
  - Good to have author names, but as long as some docs, the mark will count
  - Don't need comments for getters/setters or variable names
  - May need someone write the UI tests (Lab 7?)
  - Commits should be small
  - Should have checks to prevent crashes (code quality)
- Admin Uid - can be hardcoded. 
- Organizer
  - separate the view s.t. 
  - no log in
  - entrants are always an organizer
- filters
  - based on dates
  - anything in the database
- demo:
  - demo features that have a specific US
  - 5pm
  - Merge everything
  - Make sure it is runnable, keep a running copy on our device.

- Demo 5pm next week, Hammad joining online.

## Progress and TODO (Sprint)
Noah:
- Progress: 
  - Profile edit US, and the firebase code for profile information. 
- TODO:
  - Polish the UI to match the figma diagrams

Bryan:
- Progress: 
  - Handled some firebase integration. 
  - Main Navigation UI bar. 
  - QR code working.
- TODO:
  - Working on notifications
  - Commiting lottery system work

Jaylin:
- Progress:
  - Finished switching to one list entrant list with status.
- TODO:
  - Finish filling in the placeholders with event data, working with Ivan
  - Finish test, possibly a UI test

Ivan:
- Progress:
  - Create events pages
- TODO:
  - 

Hassan:
- Progress:
  - Admin functionality
  - Admin work. 
  - Remove events
  - filtering functionality
- TODO:
  - Will finish remove profiles.

Hammad: 
- Progress:
  - Worked on Entrant browse events, browse the list 
- TODO:
  -  

# March 06, 2026 - Additional meet
- Defined code organization, done
- Decided on firebase organization, done
- Review halfway goals, done?
- Review task split (make sure every assigned at least 3 issues), done

# March 04, 2026
## Progress and TODO (Sprint)

Ivan:
- Progress: 
   - worked on event class, and firebase integration. UI for entering text. 
- Next week: 
   - finish event stuff, related events, javadoc comments, tests

Bryan:
- Progress:
   - set up firebase and link to repo. Problem creating delete event, but other implementations not in yet. Will log an issue to show work on database. Worked on UML.
- Next Week: 
   - Will work on QR code US next, already in progress. 

Jaylin:
- Progress:
   - basic updates to figma not done, will add to github soon. Waiting list US, and event details. UI for details page, firebase class, recommended organization. 
- Next week:
   - Add author comments
   - Finish waitlist tests and move to next US. Finish updating the figma. 

Noah:
- Progress:
   - worked on US device ID and integration. Add comments and author name
- Next week:
   - User profile, edit information

Hassan:
- Progress:
   - Created and tested UI for admin US
- Next week:
   - Will integrate into the main branch, and work on the firebase part. 

Hammad:
- Progress
   - N/A, sick.
- Next Week:
   - Will work with Ivan on event display pages

ALL:
- Assign US in project board as related to our tasks
- Meeting on Friday (respond to invite)
- Review the halfway point

## TA Feedback
- All share database responsibilities 
- Images will need to be encoded and decoded to be added to the app through firestore. (to meet size requirements)
- Make sure the work we do is better coordinated, work on communication

# Feb 25, 2026
- Initial Questions
   - Better UI, automatically an entrant and can switch
      - New US will have organizer as an entrant
      - Will need to reconsider reusing UI for both 
   - Meeting notes count as sprint deliverable
   - recommendation on how to split tasks: consider team mate strengths and learning goals. Front-end/back-end (make sub-issues for UI if this is how we do it, to show completion), or issue by issue, admin/notifs/maps split into sections. Benefit of one person in charge on integration into main. 
**All of our work should be reflected in the github.** 
   - Make issues for tasks like "make UML" if want more concrete recordings. 

- Requirements:
   - project in repo
   - US are assigned
   - Firebase is set up (earlier the better)
   - Use UI/Model/Database type organization for Android studio code files
   - Use code documentation, author name, TODO list (what's left in that file), use a version number
   - When you finish, use a PR, someone can suggest before it is accepted
   - Tests, do one for each class
   - **Code, tests, comments**
   - Have specific branches (feature branches), when you close the issue, PR put up.
      - Reviewers should check for comments and for test cases added
   - commits should be small with good messages in them. 

- TA Feedback:
  - Assign US, clone repository, make progress on the code. 
  - Still reviewing Proj 2 submission.

## Week 1 Sprint Project Part 2
About 7 story points each week, changes based on added additional tasks. 
- Firebase should be started. 
- Decided on how to split up workload. 

### TODO:

- Jaylin:
   - (Ongoing task) Update figma UI and Story Boards as needed. 
   - US 01.06.02
- Noah: 
   - (Ongoing task) integration of PR. (Review and allow changes to the main branch, look for code doc, test cases, working version) 
   - US 01.02.01
- Bryan: 
   - Going to start trying to set up firebase
   - To share the draw.io file to all group members
   - Base Framework
   - QR Code US_01.06.01
- Hammad: 
   - (Ongoing task) integration of PR. (Review and allow changes to the main branch, look for code doc, test cases, working version) 
   - 
- Hassan: 
   - (Ongoing task) integration of PR. (Review and allow changes to the main branch, look for code doc, test cases, working version) 
   - 
- Ivan 
   - To create initial Android studio project. 
   - US 02.01.01


- ALL: 
   - Assign and complete one user story each (by Feb 2) (To be added to individual tasks above.)
      - Then decide how we want to split the workload of the rest. Update Sprint notes here as needed. **(by Feb 2)**
   - Let Jaylin know about any changes we have added to UI and Storyboard 
   - Shared UML responsibilities. As we work on adding classes to the code, add them to UML

# Feb 11, 2026
- Housekeeping:
   - Marks are based off of individual contribution per meeting check in, at the beginning of meetings next week we will start by sharing individual contributions. Individual marks will be given and combined with peer review at the end.

- Issues feedback: 
   - Include a small descriptor in title of the US issue entry.
   - If referencing another user issue, mention the US number in the acceptance criteria.
   - Sub-issues to include would be directly related issues such as "make change ... to UI".

- UI Feedback:
   - Icons on UI are helpful, continue to include them (ex. Profile icon on current draft)
   - Maintain consistent colouring
   - marks for UI/storyboard are based off if all user story numbers are represented in the story board. 
   - TA prefers figma tool style UI (rather than draw.io), but as long as consistent it will not be deducted. 
   - Suggestion: "hamburger style UI" -> add a top bar to switch between current and past events on the events page, rather than keeping it in profile section
   - profile page is cluttered, use boxes for different sections. 

- Story boards:
   - user story numbers on the story board need to be included to indicate where each US is addressed. 
   - draw arrows between different screens to show what each click would do, so include labeled transitions. 
   - divide story board by categories like entrant 

- Other TODO:
   - list of all user stories that we will write the code for in part three. Can add label "Halfwaypoint", and can put list in wiki. 
      - at least 40% of stories need to be chosen
      - mix of risk levels included
      - choose based on importance to utility (need database, create event etc.)
   - Need to have CRC Cards

- If we want feedback for specific portions we can reach out to TA (specific questions only, ex: "is criteria met on this issue"), over email. 


## TODO:
   - Ivan: working on Organizer issues
   - Noah: Working on User issues
   - Hassan: Working on Admin issues 
   - Jaylin: to try figma for UI diagrams, work on new UI, create storyboard draft to review with team
   - Bryan J: Create CRC cards
   - Hammad: Support as needed in tasks (will track for upcoming meeting report). Collaborate on CRC cards. 

   - ALL: Review each others work + provide feedback (ensure requirements are met)
      - Review Issues when completed (All labels included, good titles, acceptance criteria)
      - Review UI and storyboard creation
      - Review CRC cards
      - Ensure every requirement is added to Github

# Feb 04, 2026
- Initial meeting with TA
   - Demo of how to create issues in Github
      - use a descriptive title
      - use labels to indicate story points (Fibonacci sequence values indicating estimated time)
      - use labels to indicate the risk level -> how important the task is to add   
   - Project part 2 overview
   - Begin recording meeting minutes in team wiki
   - emphasis on using Github for all collaboration

## TODO (ALL):
   - Create Project Board similar to example
   - Get started on creating issues for the user stories for feedback in next meeting
   - Can create UI mockup for feedback, to discuss storyboards next meeting