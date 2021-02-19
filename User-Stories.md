# Login

##### As an authorized user I want to able to create notebooks and questions. 

### Questions

-   Will the user enter a username or an e-mail address to login?
    -   The user will enter a valid e-mail/password combination to login
-   Which route(s) will be used for login?
    -   The user will login via the `/login` route
-   Which route(s) will the user be redirected to after successful login?
    -   The user will be redirected to the homepage located at the `/` route
-   What will happen if the user attempts to login with an e-mail that does not yet exist in the database?
    -   The user will see an error message on the page, `Invalid e-mail or password`
-   What will happen if the user attempts to login with an incorrect password?
    -   The user will see an error message on the page, `Invalid e-mail or password`
-   Will logging in utilize session-based or token-based authorization?
    -   Logging in will utilize session-based authorization

### Acceptance Criteria

1. Given that I'm an unauthorized user and
    - When I'm on the `/login` route
    - Then I am presented with a login form with e-mail and password fields, a "Login" button to submit the form, and a "Register" hyperlink
2. When I fill out and submit the form with an incorrect e-mail/password combination by pressing Enter or the "Login" button
    - Then I am presented with a red error message that states, `Invalid e-mail or password`.
3. When I fill out and submit the form with an e-mail that does not exist in the database by pressing Enter or the "Login" button
    - Then I am presented with a red error message that states, `Invalid e-mail or password`.
4. When I fill out and submit the form with a valid e-mail/password combination by pressing Enter or the "Login" button
    - Then I will be redirected to the `/` route (homepage)
5. When I click the "Register" hyperlink
    - Then I will be redirected to the `/register` route
6. Given that I am a logged-in/authorized user
    - When I refresh the homepage at the `/` route
    - Then I will see a "Logout" hyperlink at the top of the page
7. Given that I am a logged-out/unauthorized user
    - When I navigate to the homepage at the `/` route
    - Then I will see a "Login" hyperlink at the top of the page

# Signup

##### As an unauthorized user, I want to be able to sign up for the website via a signup form, so that I can access CodeNote

### Questions

-   Will the user enter a username and an email address to signup?
    -   User will sign up with valid credentials
-   Will we confirm their password during signup?
    -   User will have to confirm their password
-   What routes will we use during signup?
    -   User will be directed to `/register`
-   Where should they be redirected to after signup?
    -   User will be directed to `/`
-   What happens if the user with the username or email already exists?
    -   Display the message `Invalid login`
-   What happens if the user enters the wrong password confirmation?
    -   Display the message `Invalid login`

### Acceptance Criteria

1. Given that I'm a user who has not signed up yet and
    - When I'm on the /signup route
    - Then there will be a signup form with an email, username, password field, confirm password field and a "Sign Up" button to submit the form
2. When I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button
    - Then at the top of the form, I will see a red message `User with that email or username already exists.`
3. When I try to fill out the form with a password shorter than 6 characters and press Enter or press the "Sign Up" button
    - Then at the top of the form, I will see a red message `Password must be at least 6 characters long.`
4. When I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button
    - Then I will be redirected to the homepage at the `/` route
5. Given that I am a user that just signed up
    - When I refresh the homepage at the `/` route
    - Then I will still be logged in

# Logout

##### As a logged-in user, I want to logout via a button on the navigation, so that I can logout

### Questions

-   Will the user be able to see the logout button in the navigation bar?
    -   User will have access to `logout` in the nav bar
-   Where will the user be redirected once the logout button is pressed?
    -   User will be redirected to `/` page
-   What will happen to their session token?
    -   Session token will be destroyed
-   Will the user still be able to see his/her notes?
    -   Logged out user can only see notes
-   Will the user still have the ability create notes and notebooks?
    -   Logged out users cannot perform these actions, nor will they see the logout button.

### Acceptance Criteria

1. When I press the logout button in the navigation bar
    - Then I will be redirected to the `/` route and my session token will be destroyed
2. Given that I am a logged out user
    - Then I will not be able to create notes
3. Given that I am a logged out user
    - Then I will not be able to see the logout button, rather I would see the login or signup button.

# Create a Note

##### As a logged-in user, I want to be able to create a note

### Questions

-   Where will a logged in user be able to create a new note?
    -   Logged in user will see a button `new note` near profile information
-   When creating a new note, where can the user edit a new note?
    -   User see new text editor on the right of the screen 
-   Are there required fields for a question?
    -   There are no required fields
-   What if the user want to delete a note?
    -   User will see a delete button when selecting the note

### Acceptance Criteria

1. Given that I'm a logged in user
    - Then I will be able to see and click on `New Note` button
2. When I clicked on `New Note`
    - Then I will see a new note in my feed untitled
3. When I edit a new note
    - The new note will be autosaved in the notes feed, and the updated at information will be updated
4. When I delete a note
    - The note will be deleted 

# Bookmark a note

##### As a logged-in user, I want to be able to save my favorite notes

### Questions

-   Where will a logged in user be able to see their favorite notes?
    -   Logged in user will see a button `Bookmarks` near profile information
-   When selecting a favorite note, will the user be able to edit the information?
    -   User can only edit the notes they create. 
-   What if the user want to delete a favorite note?
    -   Users can undo the bookmark.

### Acceptance Criteria

1. Given that I'm a logged in user
    - Then I will be able to see and click on `Bookmark` button
2. When I clicked on `Bookmark`
    - Then I will my feed of bookmarked notes
3. When I bookmark a new note
    - The note will be saved in my bookmark feed
4. When I delete a note in bookmarks
    - The note will be no longer be in the feed

# Make a note private or public

##### As a logged-in user, I want to be able to set my notes to either private or public

### Questions

-   Where will a logged in user be able to set the status of their notes?
    -   Logged in user will see a toggled private and public key at the top of the text editor
-   When a note is public, can other users see it?
    -   Users can see public notes in the global tab. 
-   What if the user wants to make a note private?
    -   Toggling the note from private to public will remove the not from global feed.
-   What if the user wants to copy a note from the feed to edit?
    -   There will be a make a copy button, and user will see the new note in their notes feed

### Acceptance Criteria

1. Given that I'm a logged in user
    - Then I will be able to see and click on `global` tab in the nav bar near my profile information
2. When I clicked on `Global`
    - Then I will my feed of global notes by other users, including my own
3. When I make a new note and toggle it to public
    - The note will saved in both my notes and the global notes. 
4. When I delete a public note
    - The note will be no longer be in the feed
5. When I make a copy of someone's note
    - The copy will be in my feed