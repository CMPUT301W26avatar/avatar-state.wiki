# Feb 19th meeting

- Michael (team manager) and 6 group members were present for this team meeting.
- Michael introduced himself as team manager, discussed his role and set expectations for the group project.
- Michael reviewed what counts for participation, (attendance to team meetings, contribution to the project development etc.)
- Michael reviewed the project general outline and deadlines
- Michael reviewed the communication channels (discord server)

# Feb 26th meeting

- Reviewed what each team member did throughout the first week and what their plans are for the upcoming week. Michael gave recommendations/tips/advice on how to approach our issues. (e.g. how we implement our Figma UI into our app)
- Discussed plans to clean up storyboard and polish Figma UI
- Discussed firebase and backend
### <br>Individual:<br>
- Alvin helped finish storyboard sequences for project part 2. Plans on polishing and cleaning up UI + storyboard formatting - blockers: none.
- Wing finished CRC cards and plans to document a plan for user story 02.06.01
- Connor starts initial CRC card mock up, plans to get some of the backend rolling - blockers: none
- Phil designed and storyboard. Plan to do frontend xml - blocks: none

# March 5th meeting

- Michael suggested we try pairing (working together in pairs to get work faster and get more things accomplished, can review and approve pr for each other right away etc.)
- We are able to decompose issues into sub-issues in case one portion of an issue is completed and another issue has yet to be completed
- Waitlist vs Event collections (can do both)
- Reviewed Notification expectations: what if the user doesn't accept or decline the invitation? → timeout, or organizer cancelled
- Removed notification issues from the halfway point storyboard.
- Removed sampling issues from the halfway point storyboard.
- Delegated, assigned some issues for project members. 
- Plan for group meetings throughout the next week
### <br>Individual:<br>
- Alvin helped organize team meetings throughout the week and organized issues/user stories for group members. Plans on working on event details (accept/decline invitations) - blockers: none
- Connor created a crude version of the app - implementing the backend logic Storage classes, ServiceLocator, FirebaseService, plan to link all of this to Phil's UI components - blockers: none
- Phil: Completed the most important UI pages - Planned on continuing on doing xml pages, Admin views/permissions, blockers - none


# March 12th meeting

- Fix documentation from before (not crc, but uml diagram)
- Next week demo
- README for repo instructions
- Michael reminded us that we have to acknowledge TA comments from project part 2.
- Reviewed requirements for project part 3 (code documentation, test cases etc.)
### <br>Individual:<br>
- Alvin implemented accept/decline invitation buttons and backend logic. Modified manageFragment to better pre-populate data when updating events. Implemented waitlist capacity for creating events. Plans to design UML class diagrams for project part 3 deliverables - blockers: none
- Connor populated recycler views in home, search, manage fragments with backend data, implement edit/create profile, edit/view details event, promote admin, wrote unit tests for AdminActivity, UserDetailsActivity, ProfileFragment. Plans to write javadocs for classes and work on invites/geolocational data/image poster over the next week  - blockers: must decide how to store images
Phil: Admin views/permissions, settups FCM for notification, created template notification class for future development - plan on setting up image storage, and updating UI mockup, blockers: None
- Ken worked on the authentication backend regarding user sign in/out/up logic. Users can now sign up and sign in using an email and password. Anonymous
  users also will get randomly assigned a username. Plans on finishing up some minor user stories before the project part 3 deadline. Blockers: N/A

# March 19th Meeting
Project Part 3 Demo!!!
- Meet before the lab demo to discuss/prepare/test-run the demo


### Individual:
- Connor wrote javadocs for classes (w/ help from Alvin), created InviteDashboardActivity that shows invited/accepted/declined entrants inside of EventDetailsActivity, fixed bugs in ManageFragment create/update events, added geo data to create/update events and to user account center>privacy, add EventMapActivity that shows all joined UserAddresses and EventAddress

Connor plans to finish US 01.08.01 and US 01.08.02 (Implement Comments)

Wing plans to finish US US 02.06.05 and US 01.01.05

Ken plans to finish QR code 

Phil plans on doing delete comments as admin and organizer, blocker: comments

# March 26th Meeting


- Michael mentioned how project part 4 and presentation is marked
- Michael clarified the definition of story 1.2.3, we must show the list of events the user has ever been a part of (waitlist, invited, enrolled etc.)

### Individual:
- Connor implemented private events creation/invites/notifications, posting/viewing comments, plans to finish coorganizer invites and noti.s for private/coorganizer invites, and other misc. issues
- Phil recap what he did last week (delete comments), what he will work on next week (storage of photos), no blockers
- Alvin recap what he did last week (testing prs, upgrading firebase plan), will work on notifications, no blockers
- Wing worked on exporting data as csv file and sharing via email, google drive, quickshare. Will work on WOW feature (post-enrollment event confirmation ticket) next week, no blockers
- Ken worked on QR codes last week, will work on user availability, no blockers
- Connor worked on . Connor will work on cancelling entrants functionality and improving UI of the app (make it look more aesthetic and professional).

# April 2nd Meeting
Final Team Meeting with Michael
- Meeting on tuesday Mar 31 for finishing up remaining user stories
- Michael details about presentation: stick to 3 minutes strict, henry will stop on the 3 minute mark.
- One minute to setup, have everything ready before you setup. 
- Prepare for questions, michael suggests we can ask him to set up a question for us to make us look better.
- Michael recommends Google Meet or zoom for demo presentations. Can have slides if you want to, or an intro video. Ideally we talk through the app.
- Practice beforehand and test devices beforehand for the demo.
- Its a skit, the goal is to sell the app. Everyone in the room are potential users. Nobody else is looking at the code just Michael. Fake it till u make it.
- README: Michael says readme is not exactly necessary and will just be extra. He said it will be helpful for resumes to set up screenshots, how to run app etc.

### Individual:
- Connor implemented coorganizer invites, noti.s for coorganizer/private invites, EventAnnouncements (generic noti.s) and UserAvailability
- Phil and Khaleel worked on notifications last week. 
- Phil finished posters
