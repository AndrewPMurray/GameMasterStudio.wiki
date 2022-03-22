## Users
  ### Sign Up
  * As an unregistered user, I want to be able to sign up for the website via a sign-up form, so I can use the site's functionality.

      - [ ] A link/button appears in the navigation for Sign Up when not already signed in
      - [ ] When clicking the link/button the user is directed to a Sign Up form.
      - [ ] After filling out the form and clicking a Submit button an account is created. 
      - [ ] If the form has errors upon submission, the errors are displayed back to the user and the form is re-rendered with fields filled with the user's previous input
      - [ ] The user is redirected to the home page.
      - [ ] The navigation bar now displays their user name and profile pic to show they are logged in

 ### Sign In
  * As an unauthorized user, I want to be able to sign into my account, so that I can access the site's functionality specific to my account

       - [ ] A link/button appears in the navigation for Login when not already signed in
       - [ ] When clicking the link/button the user is direct to a login form requiring email and password.
       - [ ] After filling out the login form with email and password and clicking a sign in button the user is logged in
       - [ ] If the user mistypes their sign in or sign in information doesn't match the database of users, a error message will be rendered and the login form will be re-rendered
       - [ ] The user is redirected to their account's home page
       - [ ] The navigation bar now displays a 'log out' button so the user knows they are logged in

 ### Demo User
  * As an unregistered user and unauthorized user, I would like to be able to sign in as a demo user, so that I can explore the site's functionality without signing up 

       - [ ] A demo user login button is clearly visible on the login page.


 ## User Homepage
### View Characters & Campaigns
  * As an authorized and logged-in user:
       - [ ] I can view my created characters & campaigns that I have created or been invited to
       - [ ] I can click on a character or campaign to be redirected to that character's or campaign's page
       - [ ] Character information will be displayed on /characters/:id page
       - [ ] Campaign information will be displayed on /campaigns/:id page 
  

 ## Character Page
### View & Edit Character Details
  * As an authorized and logged-in user:
       - [ ] I can view and edit all details of my character, including stats and equipment
       - [ ] If I am part of a campaign and click on a character that I did not create, I can view only limited info (i.e. name, class, biography, etc.)
       - [ ] I can delete my character if I no longer want them on the website


 ## Campaign Page
### View & Edit Campaign Sections & Articles
  * As an authorized and logged-in user:
       - [ ] I can view all details of a campaign I have been invited to, including characters in the campaign, sections, and articles
       - [ ] I can create and edit sections and articles
       - [ ] If I am the owner of the campaign, I can delete sections or articles
       - [ ] If I have not been invited to a campaign, a page will display letting me know I do not have permission to view that campaign