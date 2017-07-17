## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### App Design

#### Objective
Provide a simple structure for users to check into club meetings and administrators to keep attendance.

#### Audience
Clubs or casual groups that meet regularly.

#### Experience
All users create an account with simply their name and options to add other predetermined characteristics (a dropdown menu with email, grade, etc.). They have the option of joining a group on the home page through a several digit code (can be extended to a QR code in the future). The group may require them to add extra information, such as grade or troop number or phone number - the user will need to input that on the join page to continue. Once they join successfully, the group appears on their home page and they can tap the group to be taken to a table of events happening. Tapping one event leads to its sign in page. All the user's information is already filled out, based on the global info they provide (name + other account info) and the info specific to the group they joined (for example, grade or troop number), so they just need to press "sign in" to forward all that information. This bypasses the need to type in name, email, etc. at every single club meeting. In the future, admins can implement verification procedures, such as location tracking or QR scans. After the user signs in, the event will be highlighted green.
All users can "create a group" (on the home page) and then become an admin of that group. Within the group, they can create events (extra button on the user-view events list), edit settings to require joining members to provide certain pieces of info, accept/deny/kick/promote members (all on the member list page), and view attendance info (possibly sent out to be reassembled on a Google sheet or somewhere).
The home page has buttons for users to edit settings and their global profile.

The MVP will probably only include: user global profile, groups/events, create groups/events, sign into events with global profile, and an "email data" option to be reassembled somewhere else.

[Back to top ^](#)

---

### Technical

#### Screens
* Loading
* Home
* Global Profile
* Join Group
* Create Group
* Group
* Event
* Create Event
* Group Members


#### External services
* Firebase

#### Views, View Controllers, and other Classes
* Views
  * GroupCollectionView
  * MemberListTableView
  * EventCollectionView
  
* View Controllers
  * LoginViewController
  * HomeViewController
  * ProfileViewController
  * JoinGroupViewController
  * CreateGroupViewController
  * GroupViewController
  * EventViewController
  * MemberListViewController

* Other Classes
  * DatabaseReference+Location
  * FirebaseService
  * UIImage+Size 

#### Data models
* User

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planing your app_
* Plan out database structure (1 hr)
* Make functional profile page (ProfileViewController) (3 hours)
* Create database service class (2 hours)
* Save user information on ProfileViewController to database

#### Week 2
_finishing a usable build_
* Build home page layout (but no logic behind it) with segue-able groups (3 hours)
* Group layout (1 hour)
* Event layout (1 hour)
* Functional event sign in page: tapping event will segue over to this page, display user profile info if already entered before, press submit, return to group page, save sign in information to database) (4 hours)
* Layout for "create event" page (1 hour)
* "Create event" button on group page segues over to CreateEventViewController, user can fill in fields and save to Firebase (4 hours)
* Configure collection view of events to let event list update automatically (4 hours)

#### Week 3
* Create TableView for members of a group (1 hour)
* Assign admin status (part of User class) to certain members. Give admins' a name flair. (4 hours)
* Group settings layout (1 hour)
* Create unique group code and save to database (2 hours)
* Join group page layout (1 hour)
* Save join group information to database (1 hour)
* Let group joined appear on user's home page and be able to navigate into (7 hours)

#### Week 4
* Only allow admins to segue into "Create Event", "Members List", "Settings (3 hours)
* Let recently joined members appear on Pending in the member's list (5 hours)
* Have pending groups show up grayed out and unable to segue on home page (1 hour)
* Allow admins to approve/deny members and move approved members out of the pending table view (4 hours)
* Allow approved members to enter a group they're approved for (3 hours)
* Delete member from pending list and delete group on member's home page if denied (2 hours)

#### Week 5
_starting the polish_
* "Create group" layout (1 hour)
* Save "create group" information to database, make the user who created the group addmin, generate unique key for group (6 hours)
* Let created group appear on home page and segue (3 hours)

#### Week 6
_submitting to the App Store_
* Polish UI

[Back to top ^](#)