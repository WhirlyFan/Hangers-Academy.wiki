## User Stories

### Sign Up

* As an unregistered user, I can access a sign up form and create a new account
  * When I’m on the sign up page:
    * I would like to be able to enter my email, username, and password
    * I would like the website to log me in upon validation of the sign-up form
  * With invalid sign-up data:
    * I would like the form to provide me with information on the failed validations
    * I would like to be able to edit my form entries to fulfill the validations for a successful sign-up

### Log In

* As a registered user, I want to be able to access a log-in form
  * When I’m on the login page:
    * I would like to be able to enter my email and password on a form
    * Upon successful completion and validation of form, I would like the site to log me in
  * With invalid login data:
    * I would like the form to provide me with information on the failed authorization.

### Demo User

* I would like to be able to click a ‘demo user’ button on the sign up form that would allow me to log in successfully as a guest so I can test the website’s full functionality

### Feature 1: Servers

* Viewing Servers
  * As a logged-in user, I can view all of the servers that I have access to
    * They should display in a vertical nav on the left
    * They should be displayed with icons(if exists), otherwise display the initials of the server names
    * Hovering over the server icon pops up the name of the server
* Creating Servers
  * When I click on the button to create a new server:
    * I can enter the name of the server I want to create and add an image to it as well
    * Once I confirm the creation of my server I should be:
      * Redirected to the newly created server
      * Given feedback about any errors
* Updating Servers
  * If I want to make changes to my server, I (as the owner) can go to the server settings
    * The current settings such as name and server icon should be displayed and I can change them
* Deleting Servers
  * When I try to delete a server:
    * (Optional) If I am the owner, it will confirm with me before fully deleting
    * If I am not the owner, I will just leave the server and no longer see myself as a member of the server

### Feature 2: Channels
* Viewing Channels
  * As a logged in user and a member of a server, I can view all channels associated with the server
* Creating Channels
  * As an owner of a server, I want to be able to click on a ‘plus’ button or right-click on the channel list to create a channel.
    * This should bring up a “Create Channel” modal that allows me to input a channel name on a form.
  * If I am not an owner, I would not have access to creating a channel
* Updating Channels 
  * As an owner of a server, I want to be able to click a ‘gear’ icon or right click the channel to update the channel name.
  * If I am not an owner, I would not have access to updating the channels
* Deleting Channels
  * (Optional) As an owner of a server, I want to be able to click a ‘gear’ icon or right click the channel to delete the channel
    * I would want to be prompted with a message asking for confirmation
  * If I am not an owner, I would not have access to delete the channel

### Feature 3: Live Chat
* Creating: As a logged-in user, I can send messages:
  * To channels in public servers for others to see
  * To private servers between me and another user
* Reading: As a logged-in user, I can read messages in channels on servers.
  * When viewing the messages of a public and private server, I can see the username of the message owner and the timestamp of when it was sent.
* Updating: As a logged-in and authorized user, I can edit the message's contents.
  * If I edit a message it will push the changes to all other viewers so they can see the changes.
* Deleting: As a logged-in and authorized user, I can delete the message's contents.
  * If I delete a message it will push the deletion to all other viewers so they can see the changes.
* (Optional) Add Tenor API Integration
  * Send and read gifs using the Tenor API

### Feature 4: Friends
* Adding/creating friends: As a logged-in user, I can add new friends
  * I can add friends by selecting other users, and be able to click a button that adds them if we are not already friends
  * (Optional) Give me a confirmation that we are newly added friends
* Reading: As a logged-in user, I can view all my friends
  * I can go to a tab that will list out all of my friends’ names
* Deleting: As a logged-in user, I can delete any of my friends
  * When viewing my friends, I am given the option to select a friend and delete them
  *(Optional) Before deleting it will ask for confirmation



