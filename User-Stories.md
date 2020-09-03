## User Story 1: Registration and Login System


As a prospective user, I want to be able to sign-up with a unique username, a password, and be able to login to access my emails.

### Priority: High
### Risk: Moderate
### Core Feature
### Story Points:

### Sub Stories:
* Upon registration, system must check for username uniqueness
* System must store passwords securely, store usernames, and store an email address (domain appended to the username) per registration
* Upon logging in, system must be communicate with MTA/Backend Server accordingly

### Task Breakdown
* Create a database to house the user information
* Write a webpage with a registration form and a login form
* Write script to handle communicating with the user info database
* Write script to handle communicating with the mail backend (MTA/SMTP,etc.)

### Acceptance Test:
1. A unregistered user must be able to register with a unique username and a password
2. Once registered, must be able to log in with a username and password
3. Be able to navigate to the main mail page (or placeholder pending User Story 2)



## User Story 2: Composing, Editing, and Sending an Email


As a prospective user, I want to be compose an email, edit it, and send it to another user.

### Priority: High
### Risk: Moderate
### Core Feature
### Story Points:

### Sub Stories:
* The user should be presented with a form for composing an email.
* The user should be able to make as many changes to the form as they wish.
* The user should be able to attach files to the email.
* The system should communicate with the MTA/backend appropriately when the user sends the email.

### Task Breakdown
* Create the form for email composition.
* Make sure the form is shown to the user at the right time.
* Create a field in the form for attaching files.
* Write script to handle communicating with the MTA.

### Acceptance Test:
1. The correct form for composing an email appears when the compose button is pushed.
2. The fields on the form allow for all the editing that the user needs.
3. The user can attach files to the email.
4. The sent emails reach their intended reciever.
