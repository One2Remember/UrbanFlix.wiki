# Testing
## Unit Testing
Because our application is fundamentally a content stream, virtually all testing was done via the emulator and on an Android phone. However, some of the business logic was consolidated into the MovieReview Class, the User Class, the PreferencesHelper Class, and the FirestoreHelper Class. Of these four, the first three were readily testable, though PreferencesHelper was a bit of a challenge, requiring including a few more external dependencies for tools designed to test Shared Preferences helper class. Unfortunately, testing FirestoreHelper was beyond the scope of this project, as it would've required emulating the application with a dummy connection to Google's Firestore using their own testing framework. While technically possible, we feel this was beyond the scope of this project.
  
### PreferencesHelper Test Suite
![PreferencesHelper](https://github.com/One2Remember/UrbanFlix/blob/master/docs/Screenshots/non-gui-screenshots/pref_helper_test.png)
  
### MovieReview Test Suite
![ReviewTest](https://github.com/One2Remember/UrbanFlix/blob/master/docs/Screenshots/non-gui-screenshots/review_test.png)

### User Test Suite
![UserTest](https://github.com/One2Remember/UrbanFlix/blob/master/docs/Screenshots/non-gui-screenshots/user_test.png)

## Integration Testing

For Integration Testing, we took a top-down approach. The first thing we implemented in the project were basic navigation features with each Activity acting as a module stub. As we fleshed out those modules, each was integrated into the larger skeleton and tested rigorously before being fully committed. By constantly rerunning emulations via AndroidStudio on different phones, we were able to ensure each module worked properly before it was fully integrated. By the time all modules had been basically functional, no additional integration testing was required. As we tweaked the individual modules, we reran the emulator, and in no cases did we ever break our original core design, showing the fundamental structure of the application interface was sound from the initial top-down design.

# Work Instance
## Movie Reviews
### Home page view
![Home Page](https://github.com/One2Remember/UrbanFlix/blob/master/docs/Screenshots/Home.png)
### Searching a movie title
![Movie Search](https://github.com/One2Remember/UrbanFlix/blob/master/docs/Screenshots/MovieSearch.png)
### Upvote/Downvote
![Brand new review](https://github.com/One2Remember/UrbanFlix/blob/master/docs/Screenshots/Review_base.png)

![Same review downvoted](https://github.com/One2Remember/UrbanFlix/blob/master/docs/Screenshots/Review_downvote.png)

![Same review upvoted](https://github.com/One2Remember/UrbanFlix/blob/master/docs/Screenshots/Review_upvote.png)

## Account Creation
### Account Creation Page
![Account Creation Page](https://github.com/One2Remember/UrbanFlix/blob/master/docs/Screenshots/AccountCreatePage.png)
### Email or Username already exist
![Account Creation Failed](https://github.com/One2Remember/UrbanFlix/blob/master/docs/Screenshots/AccountCreation_Fail.png)

## Account Login
### Account Login Page
![Login Page](https://github.com/One2Remember/UrbanFlix/blob/master/docs/Screenshots/AccountLogin.png)
### Failed Login - Incorrect Username or Email
![Login Failed](https://github.com/One2Remember/UrbanFlix/blob/master/docs/Screenshots/Login_Fail.png)
### Account Page
![Account Page](https://github.com/One2Remember/UrbanFlix/blob/master/docs/Screenshots/AccountPage.png)

## Create a Review
### Create Review Page
![Create a Review](https://github.com/One2Remember/UrbanFlix/blob/master/docs/Screenshots/CreateReview.png)
### Home page - Before
![Before](https://github.com/One2Remember/UrbanFlix/blob/master/docs/Screenshots/Home.png)
### Home page - After
![After](https://github.com/One2Remember/UrbanFlix/blob/master/docs/Screenshots/Home%20Page_After.png)

# Database Instance

## Movie Review Creation
### Before Making a New Review
![Before new review](https://github.com/One2Remember/UrbanFlix/blob/master/docs/Screenshots/non-gui-screenshots/db_before.png)
### Making New Review On the App
![Before new review phone](https://github.com/One2Remember/UrbanFlix/blob/master/docs/Screenshots/non-gui-screenshots/db_before_phone.png)
### After Adding New Review
![After new review](https://github.com/One2Remember/UrbanFlix/blob/master/docs/Screenshots/non-gui-screenshots/db_after.png)

## Account Creation
### Before making new account (credentials hidden for security)
![Before new account](https://github.com/One2Remember/UrbanFlix/blob/master/docs/Screenshots/db_users_before.png)
### After making new account (credentials hidden for security)
![After new account](https://github.com/One2Remember/UrbanFlix/blob/master/docs/Screenshots/db_users_after.png)