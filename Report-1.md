# User stories

* Deadline: 06.03.2018 22:00
* Kirill is responsible for Android project.
* Konstantin is responsible for iOS project.
* Natalja is responsible for Spring server.

## Auth / Registration 
### As a user I want to be able to create account.
* Create GUI for register. **Complexity: 1/2**
* Implement register logic on client side. **Complexity: 1**
* Implement register logic on server side: **Complexity: 2**
  * Receive request
  * Check data
  * Save data
### As a user I want to login into existing account.
* Implement authorization logic on server side: **Complexity: 2**
  * Check data provided by user.
  * Generate token and send it to the user.
* Token system: **Complexity: 1/2**
  * Encrypt token using existing encryption techniques.
* Implement authorization logic on client side: Sending login request. **Complexity: 1/2**
* GUI for login. **Complexity: 1**
### As a user I want app to save my login state to sign in only once.
* Storing user credentials to save state. **Complexity: 1/2**
* Check stored token when app is opened. **Complexity: 2**
* Create table in database for tokens. **Complexity: 1**
### As a user I want to see actual info concerning my account when I open appropriate page in the app.
* App side should send request to the server with user token attached. **Complexity: 1/2**
* Server should receive response and do the following: **Complexity: 3**
  * Handle request
  * Take necessary data from DB
  * Make JSON file with these data
  * Send JSON response to the client side.
* Parse JSON and set data to view. **Complexity: 3**

## Quests

### As a user I want to create quests so that other users could take them.
* GUI for creating quests. **Complexity: 1**
* Sending request to the server with new quest data. **Complexity: 1**
* Create DB for storing quests data. **Complexity: 1/2**
* Server should receive user request to create quest and write data to DB. **Complexity: 1**
### As a user I want to see quests created by others.
* GUI for all quests. **Complexity: 2**
* App should ask server to send quests list by sending request. **Complexity: 1**
* Server should receive request and send quests list to the client side. **Complexity: 1**
### As a user I want to take quests created by others.
* GUI elements for taking quest. (buttons etc.) **Complexity: 1**
* App should inform server that user has taken a quest. **Complexity: 1**
* Server writes down to the DB that user has taken the quest. **Complexity: 1/2**
### As a user I want to submit my proof for quest.
* GUI for submitting proof. **Complexity: 3**
* App should send proof’s data to the serve including media files. **Complexity: 3**
* Server should write these data to the DB and save image to the storage on server  side. **Complexity: 3**
### As a user I want to see proofs sent by other people 
* GUI for seeing proofs. **Complexity: 3**
* App should request proofs of finishing a certain quest from the server. **Complexity: 1**
* Server should collect all proofs and send to the user. **Complexity: 2**

# RAPORT 
## Konstantin:
* Created iOS application
* Created static GUI for most screen in application
* Created animated login and registration screens
* Implemented authorization and registration (now working with fake API) [networking, front-end logic, hashing etc]
* Manually tested implementation of auth and registration
* Connected some third party libraries with cocoapods
* Created skelethon classes for Questing 
* Participated in group discussions concerning project.
* Tried to prove amazon I’m not a robot. 3 days in a row. 
* Played poker.

## Kirill
* Created android app project and found third-party things to use.
* Created necessary views to use in future (login/register/feed/quests/profile)
* Started adding API functions to the app. (i.e. login using FakeAPI already works. Now it is necessary to replace FakeAPI with real api implementation.)
* Participated in group discussions concerning project.
* Played poker.

## Natalja:
* Drew logo
* Chose colors
* Participated in group discussions concerning project.
* Learned much about Spring
* Created basic Spring application
* Created and connected database
* Created main project architecture
* Created tables, services, controllers and repositories for authorization.
* Played poker.

**We need some public server. :(**
**Natalja asks for help: I need help from a person, who understands Spring. We would have a nice conversation.**