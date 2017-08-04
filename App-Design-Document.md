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

---

### App Design

#### Objective
My application allows users to input selected activities or metrics on what they do in a given day. The user has the ability to choose what they want to track and the premium version of the application will run analyses for them based on the information they provide. The goal of the app is to help people use data to positively affect their day to day life.

#### Audience
* I will be targeting people in the age range of 20-35 as they will have to be comfortable with technology and want to start tracking their activity to improve their lives
* My ideal customer is educated or currently in school
* My ideal customer is interested in data tracking, optimization, and has a curious mind
* My ideal customer’s income is not that important to this application but I would expect the average user to be higher income than average
* My ideal customer is a highly functional individual who wants to improve their productivity or track their productivity through my application
* My ideal customer uses this application daily, at the end of their day and checks it weekly for insights or to see how their week went

#### Experience
* As a normal user, you can:
    * Input your daily activities (via the application or a push notification ideally)
    * See your weekly, monthly, yearly progress
    * Select and always customize the metrics you want to keep track of
    * View your streak for number of days doing a certain thing or general number of days logged in a row
* Users will choose to open my application because the longer they use the application the more useful it is in their day to day life
* The benefit to users is the ability to conveniently keep track of the things they do in a given day, the longer they use it the more knowledge they have on their life and data they track to improve their life if they so choose
* Users should feel like they are using an app whose core purpose shines through in every aspect be that design or functionality
* Similar look and feel applications:
    * Headspace
    * NYT
    * Medium
    * Air BNB
    * Duolingo

[Back to top ^](#)

---

### Technical

#### Screens
* Login screen
    * Logo and title
    * Username and password creation (Firebase?
    * APIs: FB/Google login
* Tutorial/Profile screen
    * Purpose: selecting what to track for the user, has to emphasis users’s free will with the app
    * Create “pods” for each metric to track
    * Some pods auto filled in to get the user started but they can change this
* Tab bar/Dashboard screen 
    * Purpose: simplifying user interaction and navigation
    * Main content is a “card” for each pod
    * Search bar in case they track a lot of pods they can find the right card right away
    * Record
        * Links to Record VC
        * Allows users to track data for each pod they use
        * Tracking feature hopefully has speech to text
    * Profile
        * Links to Profile VC
        * Allows users to get into their profile
* History screen
    * Purpose: visualization of each pod
    * Visualizations via Charts API
    * Calendar of MTD w/ goals and what days have hit the goals
* Record screen
    * Purpose: tracking the pods, the core feature of the application 
    * Ability to go back to previous days to update/add to a given pod
* Profile screen
    * Purpose: keep track of user stats, allows user to manage settings, outside of MVP you can add buddies
    * My stats
        * Current streak of days tracked in a row
        * Total number of pods tracked
        * Total days recorded
    * My milestones
        * View and set goals
        * Journey
            * Milestones (goals) met on a visual representation similar to headspace

#### External services
* Likely will use Firebase to handle user info and data storage as well as user authentication 
* Facebook and Google login will make the login process easier for users and fit the standard that most applications are going towards 
* I will likely use Swifty JSON because it seems like a good tool
* I am currently searching for an API to show the visualization of the data and currently I’m hoping to use Charts API

#### Views, View Controllers, and other Classes
* Views
  * [list all views you will need]
* View Controllers
* Login and Create Username VC
    * Purpose: Handles login logic and username collection (authenticated through Firebase) and passes information to the user service class
    * Needs: 
        * Label
        * Img view
        * Text field x2
        * FB/Google API login
* Tutorial/Profile VC
    * Purpose: Handles user information 
    * Needs: 
        * Label x2
        * Text field x5 
            * Needs to allow user to add more if they want
* Tab bar/Dashboard VC 
    * Purpose: Handles all other tabs 
    * Needs: 
        * Table view 
        * Search bar
        * Views times how ever many pods they track
        * Tab bar w/ record and profile
* History VC
    * Purpose: Loads and presents the users tracked data so far (using Charts API)
    * Needs: 
        * Label
        * View x2
* Record VC
    * Purpose: Handles data input
    * Needs: 
        * Labels times how ever many pods they track
        * Text fields times how ever many pods they track
        * Current date
        * Button to go back to previous date and values associated with that date
* Profile VC
    * Purpose: Handles user profile
    * Needs: 
        * Table view
        * Img view
        * Label
        * Settings button
        * Label
* Other Classes
  * Possibly a class for every VC? I don't fully understand how this part works

#### Data models
* User
    * Used to store username
* History 
    * Used to store the data that the user inputs

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1: Planning application
    * Monday/Tuesday
        * 16 hours: Makeathon as practice for this project
    * Wednesday
        * 4 hours: Finalize MVP and App design doc/research methods for self input (speech to text, ai, etc.)
        * 2 hours: Xcode, Cocoa Pods, Firebase, Charts set up 
        * 1 hour: Folder and project structure set up
    * Thursday
        * 5 hours: Create login VC
        * 2 hour: Build user class
    * Friday
        * 3 hours: User Authentication with Firebase
        * 3 hours: User login persistence  
        * 1 hour: User testing
#### Week 2: Setting up core features
    * Monday
        * 3 hours: Build Tutorial/Profile VC 
        * 3 hours: Build Tab Bar VC 
    * Tuesday
        * 3 hours: Build Record VC
        * 3 hours: Build Profile VC
    * Wednesday
        * 1 hour: Build My Stats (in Profile VC)
        * 1 hour: Build My Milestones (in Profile VC)
        * 2 hours: Build pod cards (in Tab Bar VC)
    * Thursday
        * 3 hours: Work on flow of application (segues etc)
    * Friday
        * 2 hours: Rescope project (is there anything I need to remove/change?
        * 1 hour: User Testing
#### Week 3: Finish core features
    * Monday
        * 2 hours: Build pod cards
        * 3 hours: Build History VC (w/ Charts API)
    * Tuesday
        * 3 hours: Build Record class
        * 3 hours: Build History class
    * Wednesday
        * 4 hours: Build Profile class
    * Thursday
        * 7 hours: Work on flow of application and connection of classes to VCs
    * Friday
        * 2 hours: Rescope project (is there anything I need to remove/change?
        * 1 hour: User Testing
#### Week 4: Submitting to app store/polish
    * Monday
        * 4 hours: Read through app store guidelines, ensure app follows, get apple development account
        * 3 hours: App Icon
    * Tuesday
        * 3 hours: App keywords and description
        * 1 hour: App screenshots
        * 3: App keywords, icon, description revisited
    * Wednesday
        * 6 hours: Submit to App Store 
    * Thursday
        * 
    * Friday
        * 
        * 1 hour: User Testing

[Back to top ^](#)