***Replace default README File***
**User Story**
As a Project Manager, I want to see a completed Readme file so that I can understand more about your project. 
**Acceptance Criteria**
- [ ] Readme located at the root of your project has been updated with info from the wiki.  
See https://github.com/adamLovettApps/JamOut/blob/main/README.md for an example. 

***

***Replace default favicon File***
**User Story**
As a Project Manager, I want to see an updated favicon so that I can easily identify your application in a list of tabs. 
**Acceptance Criteria**
- [ ] Favicon has been updated from the default icon provided by the project starter. See https://www.favicon-generator.org/ for a simple favicon generator 

***

***Deploy for the first time***
**User Story**
As a Developer, I want to deploy my starter app to Heroku so that I can make sure I can deploy changes consistently. 
**Acceptance Criteria**
- [ ] The cloned starter app has been deployed to Heroku.

***

***Create About Links on the Home Page***
**User Story**
As a Developer, I want to display links to my GitHub and LinkedIn profiles so that prospective hiring managers can learn more about me after looking at my project. 
**Acceptance Criteria**
- [ ] Links to your LinkedIn and GitHub profiles should appear on the homepage of your application 

***

***Sign Up Functionality***
**User Story**
As a User, I want to create an account so I can use the website. 
**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Sign Up (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a sign up form.
- [ ] After filling out the form and clicking a Submit button an account is created. 
- [ ] A message is displayed to the user indicating that the account has been created. (optional)
- [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user has some indication that the user is now logged in. 

***

***Login Functionality***
**User Story**
As a User, I want to login with my previously created account so I can use the website. 
**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log In (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a login form. 
- [ ] After filling out the form with username and password and clicking a Login button the user is logged in.  
- [ ] A message is displayed to the user indicating that the user has successfully logged in (optional) 
- [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user can visually identify they’ve been logged in by having their username displayed in the navigation bar. 

***

***Error handling Complete***
**User Story**
As a Developer, I want to validate the LogIn/Signup forms being submitted so my users have a good experience when using my application. 
**Acceptance Criteria**
- [ ] (Log In) If the username/password combination is wrong, or the user does not exist the login fails. 
- [ ] (Log In) A message is displayed to the end user indicating which fields are invalid. 
- [ ] (Sign Up) If the username/email already exists, the signup form fails
- [ ] (Sign Up) A message is displayed to the end user indicating which fields are invalid. 

***

***Logout Functionality Complete***
**User Story**
As a Logged In User, I can log out of my account so I can ensure it isn’t used without my permission. 
**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log Out (only when logged in)
- [ ] When clicking this button/link the session ends and the user is logged out. 
- [ ] When refreshing the page or traveling to other pages the user does not appear to be logged in 
- [ ] The logged out user can log in with a separate account without issue. 

***

***Demo Login Functionality Complete***
**User Story**
As a Project Manager, I can use a Demo Account so that I can use the application without having to use the signup form.  
**Acceptance Criteria**
- [ ] A link/button appears in the navigation form and/or Login Form titled “Demo Login”  (only when logged out)
- [ ] When clicking this button/link the user is automatically logged in as a Demo User (a previously created account for testing) without the need to fill out the signup/login form. 
- [ ] The user is redirected as if they successfully completed the Log In form.

***

***Auth Styling Complete***
**User Story**
As a User, I would like to see at least basic styling on the signup and login forms so that the application doesn’t appear too similarly to the default application provided. 
**NOTE**: Specific style choices are up to you. But use common sense given your time, ability and wireframes. 
**Acceptance Criteria**
- [ ] Sign up and Login forms have been styled appropriately. 

***

## Songs/playlists

***Creating a Playlist***
**User Story**
As a logged-in user, I want to be able to create a new custom Playlist by clicking a "Create Playlist" button.
**Acceptance Criteria**
- [ ] A link/button appears in the home page titled "Create Playlist".
- [ ] On click, the button causes a new playlist to be created and displayed on the home page.

***Viewing a Playlist***
**User Story**
As a logged-in user, I want to be able to view a custom playlist by clicking a link in my list of playlists. 
**Acceptance Criteria**
- [ ] The home page includes a list of my playlists.
- [ ] Clicking a playlist link in my list of playlists causes the detail page for that playlist to be displayed.

***Playing a Song***
**User Story**
As a logged-in user, I want to be able to play a song by clicking a "play" button any time I am able to view the song.
**Acceptance Criteria**
- [ ] A play button is displayed for each song in a playlist.
- [ ] Clicking the play button causes the song player to play the song.

***Pausing a Song***
**User Story**
As a logged-in user, when I am playing a song I want to be able to click a "pause" button that will pause the playing of the song.
**Acceptance Criteria**
- [ ] When the song is playing, clicking a pause button in the song player causes the song to pause.

***Adding a Song to Playlist***
**User Story**
As a logged-in user, when I am viewing a song/playlist I want to be able to add a song to one of my custom playlists.
**Acceptance Criteria**
- [ ] When a song can be viewed, I can click a button that displays a drop-down menu listing my playlists and can select the playlist to which I want to add the song.

***Deleting a Song from Playlist***
**User Story**
As a logged-in user, when I am viewing a custom playlist I want to be able to delete a song.
**Acceptance Criteria**
- [ ] When viewing songs in my playlist, I can click a button that displays a drop-down menu allowing me to delete the song.

***Deleting a Playlist***
**User Story**
As a logged-in user, I want to be able to delete my playlist.
**Acceptance Criteria**
- [ ] When viewing my playlist or from my list of playlists, I can click a button that displays a drop-down menu allowing me to delete the playlist.

***

## Follows

***Following a Playlist***
**User Story**
As a logged-in user, I want to be able to follow another user's playlist.
**Acceptance Criteria**
- [ ] When viewing another user's profile page, I am able to see a list of their public playlists.
- [ ] Whenever I am able to view another user's public playlist, a link/button appears that allows me to follow that playlist.
- [ ] Other users' playlists that I follow are displayed in my playlist library.

***Unfollowing a Playlist***
**User Story**
As a logged-in user, I want to be able to unfollow another user's playlist.
**Acceptance Criteria**
- [ ] Whenever I am able to view another user's public playlist, I can access a button that allows me to unfollow that playlist.
- [ ] Other user's playlists that I unfollow are no longer displayed in my playlist library.

***Follawable Playlist***
**User Story**
As a logged-in user, I want to be able to have my public playlists be followed by other users.
**Acceptance Criteria**
- [ ] When another logged-in user is viewing my profile page, they are able to see a list of my public playlists.
- [ ] Whenever another logged-in user is able to see my public playlist, a link/button appears that allows them to follow it.
- [ ] My playlists that other users' follow are displayed in their playlist library.

***Following another User***
**User Story**
As a logged-in user, I want to be able to follow another user.
**Acceptance Criteria**
- [ ] When viewing another user's profile page, I can access a button that allows me to follow that user.
- [ ] When I am following a user, a button appears on their profile page indicating that I follow them.
- [ ] From my profile page I am able to access a link to a page that displays a list of users I follow.

***Unfollowing another User***
**User Story**
As a logged-in user, I want to be able to unfollow another user.
**Acceptance Criteria**
- [ ] When viewing the profile page of a user I follow, I can access a button that allows me to unfollow that user.
- [ ] When I am not following a user, a button appears on their profile page indicating that I do not follow them.

***Being followed by another User***
As a logged-in user, I want to be able to be followed by another user.
**Acceptance Criteria**
- [ ] Another logged-in user is able to view my profile page and access a button that allows them to follow me.
- [ ] When I am not following a user, a button appears on their profile page indicating that I do not follow them.
- [ ] From my profile page I am able to access a link to a page that displays a list of users who follow me.

***Dropping a follower***
**User Story**
As a logged-in user, I want to be able to force another user who follows me to stop following me.
**Acceptance Criteria**
- [ ] From the profile page of a user who follows me, I am able to access a button that allows me to drop myself from their following list.

***

## Search

***Searching for Songs/Playlists***
**User Story**
As a user, I want to be able to use a search box to search for songs and playlists.
**Acceptance Criteria**
- [ ] I can enter search terms in a search box and the browser will display matching songs and playlists.
- [ ] I can view matching songs and playlists by clicking the displayed results.





