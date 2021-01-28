## Login 
  As an unauthorized user, I want to be able to login in to my personal account via a form so that I can see all my account details. 
### Questions
  * Is the user signing up with an email or a username? 
    * They should use an email
  * What happens if the user enters the wrong email?
    * They get a vague error message 'Invalid Login Credentials'
  * What happens if the user enters the wrong password?
    * They get a vague error message 'Invalid Login Credentials'
  * What happens if they successfully login?
    * They get redirected to /
  * What happens if they do not have an account? 
    * They get a vague error message 'Invalid Login Credentials'
    * NOTE: there will be a button on the login page that encourages users to sign up for an account
  * What happens if they fail to login more than 5 times? 
    * This will be a future concern for a future time
  * What happens if they don't want to enter their personal information? 
    * Have guest login/entry 
  * What kind of authentication should we use? 
    * Bcrypt
### Acceptance Criteria 
  1 Given that I am a logged out user
    * When I am on the / route
      * Then there will be a nav bar at the top with a button for signing up and button for logging in
    * When I click on the login button
    * When I enter the wrong email  
      * Then I get an error message 'Invalid Login'
    * When I enter the wrong password
      * Then I get an error message 'Invalid Login'
    * When I enter the right password and email
      * Then I am redirected to /homepage
    * When I click on the button Continue as Guest
      * Then I am logged in as a guest user and redirected to /homepage
    * When I try to navigate to a page other than the login
      * Then 
  2 Given that I am a logged in user
    * When I refresh any page I will stay logged in