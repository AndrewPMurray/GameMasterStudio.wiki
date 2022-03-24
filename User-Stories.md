## Users
  ### Sign Up
  * As an unregistered user, I want to be able to sign up for the website via a sign-up form, so I can use the site's functionality.

      - [X] A link/button appears in the navigation for Sign Up when not already signed in
      - [X] When clicking the link/button the user is directed to a Sign Up form.
      - [X] After filling out the form and clicking a Submit button an account is created. 
      - [X] If the form has errors upon submission, the errors are displayed back to the user and the form is re-rendered with fields filled with the user's previous input
      - [X] The user is redirected to the home page.
      - [X] The navigation bar now displays their user name and profile pic to show they are logged in

 ### Sign In
  * As an unauthorized user, I want to be able to sign into my account, so that I can access the site's functionality specific to my account

       - [X] A link/button appears in the navigation for Login when not already signed in
       - [X] When clicking the link/button the user is direct to a login form requiring email and password.
       - [X] After filling out the login form with email and password and clicking a sign in button the user is logged in
       - [X] If the user mistypes their sign in or sign in information doesn't match the database of users, a error message will be rendered and the login form will be re-rendered
       - [X] The user is redirected to their account's home page
       - [X] The navigation bar now displays a 'log out' button so the user knows they are logged in

 ### Demo User
  * As an unregistered user and unauthorized user, I would like to be able to sign in as a demo user, so that I can explore the site's functionality without signing up 

       - [X] A demo user login button is clearly visible on the login page.


 ## User Homepage
### View Characters & Campaigns
  * As an authorized and logged-in user:
       - [X] I can view my created characters & campaigns that I have created or been invited to
       - [X] I can click on a character or campaign to be redirected to that character's or campaign's page
       - [X] Character information will be displayed on /characters/:id page
       - [X] Campaign information will be displayed on /campaigns/:id page 
  

 ## Character Page
### View & Edit Character Details
  * As an authorized and logged-in user:
       - [X] I can view and edit all details of my character, including stats and equipment
       - [X] If I am part of a campaign and click on a character that I did not create, I can view only limited info (i.e. name, class, biography, etc.)
       - [X] I can delete my character if I no longer want them on the website


 ## Campaign Page
### View & Edit Campaign Sections & Articles
  * As an authorized and logged-in user:
       - [X] I can view all details of a campaign I have been invited to, including characters in the campaign, sections, and articles
       - [X] I can create and edit sections and articles
       - [X] If I am the campaign owner, I can delete sections and articles
       - [X] If I have not been invited to a campaign or I do not own that campaign, a page will display letting me know that the page cannot be found

 ## Search (Bonus)
### Search in campaigns
  * As an authorized and logged-in user:
       - [ ] If I own a campaign, or I have been invited to one, I can search on the campaign to find articles by title or content, based on my search input.