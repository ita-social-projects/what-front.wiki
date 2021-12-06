[WIP]
### Auth feature

#### Process
- Every user who wants to enter the system should log in by entering __Email address__ and __Password__
- The system checks if the user is already registered
- If the user's email address and password are correct, the user is logged in and redirects to the homepage.
- Each user role has different functionality

#### Requirements
- __Email address__ field is empty by default. Input only allowed in the mail address format
- __Password__ field is empty by default. All characters entered the field must be converted to asterisks
- __Sign In__ button is enabled
[EDIT] 
- [__Log In__ button is enabled.]
- __Forgot Password__ link is enabled and in future routes to forgot password component
- __Registration__ link is enabled and routes to the registration form
- __Loader__ is rendered while a request is sent to the server

![Auth](https://user-images.githubusercontent.com/50587976/105747065-f48b8380-5f48-11eb-9350-ad83d24834a4.png)

![Auth adaptive](https://user-images.githubusercontent.com/50587976/105747135-0ec56180-5f49-11eb-9bee-a66697c5cc36.png)

#### Errors
Description | Result
--|--
The email address field is empty and the user pressed the Sign In button | This field is required 
The password field is empty and the user pressed Sign In button | This field is required
The email address field is filled by the wrong email | Invalid credentials
The password field is filled by the wrong password | Invalid credentials
Credentials are invalid | Request failed with a status code 401

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)