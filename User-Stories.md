## User Story 1: Registration and Login System


As a prospective user, I want to be able to sign-up with a unique username, a password, and be able to login to access my emails.

### Priority: High
### Risk: Moderate
### Core Feature
### Story Points:

### Sub Stories:
* Upon registration, system must check for username uniqueness
* System must store passwords, store usernames, and store an email address (domain appended to the username) per registration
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


As a prospective user, I want to be able to compose an email, edit it, and send it to another user.

### Priority: High
### Risk: Moderate
### Core Feature
### Story Points:

### Sub Stories:
* The user should be presented with a form for composing an email.
* The user should be able to make as many changes to the form as they wish.
* The system should communicate with the MTA/backend appropriately when the user sends the email.

### Task Breakdown
* Create the form for email composition.
* Make sure the form is shown to the user at the right time.
* Write script to handle communicating with the MTA.

### Acceptance Test:
1. The correct form for composing an email appears when the compose button is clicked.
2. The fields on the form allow for all the editing that the user needs.
3. The sent emails reach their intended receiver.



## User Story 3: Forwarding an Email


As a prospective user, I want to be able to forward an email to another user.

### Priority: Medium
### Risk: Low
### Core Feature
### Story Points:

### Sub Stories:
* The user should be presented with a form for composing an email with the subject line and content box filled with the contents from the email to be forwarded.
* The field for the recipient's email address should be left blank to allow the user to enter the address of his intended recipient.
* The user should be able to edit the email.
* The system should communicate with the MTA/backend appropriately when the user sends the email.

### Task Breakdown
* Create a function for opening a form for composing an email and inserting the subject and content of the original email into the form.

### Acceptance Test:
1. The correct form for composing an email appears with the content box and subject line filled when the forward button is pushed.
2. The field for the recipient is not filled.
3. The forwarded emails reach their intended receiver.



## User Story 4: Viewing and Searching


As a prospective user, I want to be able to search through the emails and view them.

### Priority: High
### Risk: Low
### Core Feature
### Story Points:

### Sub Stories:
* Upon logging in, user must be provided with a text box to search for a specific keyword that could mail id/name/etc.
* Upon searching, the system should communicate with the database and the user should be able to view the requested information and access it.

### Task Breakdown
* Create a field for text box for searching.
* Write script to handle the calls from the database.

### Acceptance Test:
1. A valid user should be able to enter a keyword in the text box.
2. On clicking the search button, emails having the keyword should be displayed.
3. On clicking any of the results, it should be accessed and viewed. 

## User Story 5: Attachments


As a prospective user, I want to be able to add attachments when sending emails and be able to receive attachments when sending emails.

### Priority: High
### Risk: High
### Core Feature
### Story Points:

### Sub Stories:
* When composing an email, the system should allow the user to add attachments.
* When viewing an email, the system should allow the user to download attachments.

### Task Breakdown
* Develop a method to allow the user to add attachments when composing an email.
* Develop a method to allow delivery of attachment when the user views an email.

### Acceptance Test:
1. A user can add attachments when sending an email.
2. The email recipient will be able to access the attachments.
3. A user can access attachments sent to them when viewing their emails. 

## User Story 6: Acceptance Test Required


As a developer, I should be able to pass all the acceptance tests and if not I should be able to fix the bugs.

### Priority: High
### Risk: High
### Core Feature
### Story Points:

### Sub Stories:
* When developing an email, the developer should be able to pass the acceptance tests for Registration and Login System.
* When developing an email, the developer should be able to pass the acceptance tests for Composing, Editing, and Sending an Email.
* When developing an email, the developer should be able to pass the acceptance tests for  Forwarding an Email.
* When developing an email, the developer should be able to pass the acceptance tests for Viewing and Searching.
* When developing an email, the developer should be able to pass the acceptance tests for Attachments.

### Task Breakdown
* Develop a method to pass the acceptance tests of all the user stories.
* Completing the test plan document.

## User Story 7: Master Password and Note App


As a prospective user, I should be able to access my notes or log into my email after signing in with a master password.

### Priority: High
### Risk: Medium
### Core Feature
### Story Points:

### Sub Stories:
* When accessing the site, user should be prompted to register with a master password or sign in with a master password.
* Upon signing in the user should be able to access their notes, sign into their email, and change their master password.

### Task Breakdown
* Develop a registration and login system for a master password with the ability to change the master password.
* Develop a notes-taking application.

### Acceptance Test:
1. A user can register and sign in with a master password.
2. A user can change their master password.
3. A user can access a notes-taking application and their emails. 

## User Story 8: Limit Repeated Authentication


Any prospective user should be have a limited number of attempts to sign in allowed before being required to wait a time period before further sign-in attempts.

### Priority: High
### Risk: Low
### Core Feature
### Story Points:

### Sub Stories:
* When a user fails to sign in after a fixed number of attempts, they shall not be able to attempt to sign in until a fixed period of time has passed.

### Task Breakdown
* Develop a system to prevent a user from attempting to sign in for a period of time after a fixed number of failures to sign in occur.

### Acceptance Test:
1. A user is locked out from signing in after a set number of failed attempts to sign in.


