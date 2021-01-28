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
1.   1 Given that I am a logged out user
     * When I am on the / route
1.       * Then there will be a nav bar at the top with a button for signing up and button for logging in
1.     * When I click on the login button
1.       * Then a form will pop up asking the user to enter their email and password
1.     * When I enter the wrong email  
1.       * Then I get an error message 'Invalid Login'
1.     * When I enter the wrong password
1.       * Then I get an error message 'Invalid Login'
1.     * When I enter the right password and email
1.       * Then I am redirected to /home
1.     * When I try to post a comment on a product
1.       * Then a form will pop up asking the user to enter their email and password
1.   2 Given that I am a logged in user
1.     * When I refresh any page I will stay logged in

## Signup
  As an unauthorized user, I want to be able to sign up for the website via a signup form, so that I can access Cryptoware Tech International
### Questions
  * Will the user enter an email to sign up or a username?
    * The user will enter an email
  * Will we confirm their password?
    * Yes we will
  * Should we include other fields to singup?
    * No, just email and password
  * Should the emails be unique?
    * Yes
  * What happens if the password confirmation is wrong?
    * We alert the user
  * Should the password need to include symbols and numbers? 
    * Yes, needs both
  * Where should we redirect a signed up user?
    * The user will be redirected to /home
### Acceptance 
  1. Given that I am a user who has not signed up yet
    * When I am on the / route
      * Then there will be a nav bar at the top with a button for signing up and button for logging in
    * When I click on the sing up button
      * Then a form will pop up with a field for email and a field for password
    * When I fill out the email form with an email that already exists
      * Then I am alerted that the account already exists and encouraged to sign in
    * 
    
 












