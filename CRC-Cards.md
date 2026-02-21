# Class: LotteryEvent
|Role| Collaborator |
|---|---|
|Linked to event organizer | Organizer
|Selects a winning user to win the lottery | LotterySelection
|Has a set of criteria for user registration | LotteryRegistration
|Has an event waitlist full of unselected users | Waitlist
|Optionally, have an event poster | PosterImage

# Class: LotteryRegistration
|Role| Collaborator |
|---|---|
|Enforce registration window (open / closed), capacity not exceeded | LotteryEvent
|Enforce waitlist capacity, criteria | WaitingList
|Optional geolocation rules | Geo

# Class: LotteryWaitlist
|Role| Collaborator |
|---|---|
|Collect entrants who express interest in this LotteryEvent| Entrant
|Enforce registration criteria for LotteryEvent in LotteryWaitlist | LotteryRegistration
|Contained within | LotteryEvent


# Class: LotteryInvitation
|Role| Collaborator |
|---|---|
|Track an offered seat/spot (sent, expiry, accepted, declined) | LotteryEvent
|Offer seat/spot to a collection of users (replacement selection) | User, InvitationService

# Class: EventSelection (service)
|Role| Collaborator |
|---|---|
|Provide random selection of entrants | LotteryEvent
| Notify respective users of selection | NotificationService

# Class: WaitlistSelection (service)
|Role| Collaborator |
|---|---|
|Provide random selection of entrants, avoid duplicates and handle replacement selection | LotteryWaitlist
| Notify respective users of selection | NotificationService

# Class: User
|Role| Collaborator |
|---|---|
|Store device-linked ID and personal info / allow editing personal info | DeviceID
|Holds and allows editing of notification preferences | NotificationPref
|Holds user event history | EventHistory
|Scan a QR code to become an entrant | QRCode

# Class: Entrant
|Role| Collaborator |
|---|---|
|Cast user as an entrant to some LotteryEvent | User
|Allow user to join/leave events | EventHistory
|Allow user to join/leave waitlists | LotteryWaitlist
|Allow user to accept/decline invitations | InvitationService

# Class: Organizer
|Role| Collaborator |
|---|---|
|Organize (create/update) event | LotteryEvent
|Upload / update event poster | PosterImage
|Create and modify registration criteria | LotteryRegistration
|Create and modify Waitlist criteria | LotteryWaitlist
|Send notifications to entrants | NotificationService
|Generate a QR code for the event | QRCode
|...|...| 

# Class: Admin
|Role| Collaborator |
|---|---|
| Moderate system (events) content: remove events/profiles/images | LotteryEvent, PosterImage, User, Entrant, Organizer
| Review notification logs | NotificationLog

# Class: EventHistory
|Role| Collaborator |
|---|---|
|Holds reference to all events attended / applied for / won / not won by a User | LotteryEvent, User

# Class: PosterImage
|Role| Collaborator |
|---|---|
| Set / updated by event Organizer using ImageService| Organizer, ImageService
| Display information for event | LotteryEvent

# Class: Geo
|Role| Collaborator |
|---|---|
| Be a geographical requirement / criteria for a waitlist or event | LotteryEvent, LotteryWaitlist
| Be a geographical snapshot for a user | User


# Class: NotificationPref
|Role| Collaborator |
|---|---|
| Set by user | User
| Communicates with NotificationService to determine whether or not to push notification | NotificationService

# Class: NotificationLog
|Role| Collaborator |
|---|---|
| Return a ledger (append-only) of logs pertaining to notifications sent per LotteryEvent/Waitlist | LotteryEvent, LotteryWaitlist
| Appended to by NotificationService | NotificationService

# Class: NotificationService
|Role| Collaborator |
|---|---|
| References NotificationPref of a user to determine whether to push a notification to them | NotifcationPref | 
| Process initiated by replacement+selection algorithm in LotteryWaitlist | WaitlistSelection
| Process initiated by selection algorithm in LotteryEvent | EventSelection

# Class: QRCode
|Role| Collaborator |
|---|---|
|...| User | 
|...| Organizer | 
|...| LotteryEvent | 
|...| QRCodeService | 

# Class: DeviceID
|Role| Collaborator |
|---|---|
|...| User | 
|... | DeviceIDService

# TO IMPLEMENT...
Service classes: classes that perform at the application level 
- EventService, ImageService, DeviceIDService, QRCodeService, ExportCSVService, NotifcationService, InvitationService, WaitlistService, EventService

DB storage/retrieval classes: persistent data repositories that Services can access
- EventRepo, ProfileRepo, WaitlistRepo, InvitationRepo, ImageRepo, NotificationRepo, RegistrationRepo 

UI classes: classes that communicate between profiles (user, entrant, admin, organizer) and services
- Map UI flowchart components to profiles, and the services that will be initiated by the UI components

# README: 
- I was being kind of hardcore in some of the domain model definitions
- i.e. something like NotificationPref can be reduced down to only being an attribute inside of the User class, and the NotificationService just queries the class attribute from the User class, but I would rather detail more, and reduce later, than make huge domain models that need to be split up later.



