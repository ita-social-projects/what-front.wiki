### Auth feature

#### Process
- Every user who wants to enter the system should log in by entering __Email adress__ and __Password__
- The system checks if the user is already registered
- If the user's email address and password are correct, the user logged in
- Each user role has different functionality

#### Requirements
- __Email address__ field is empty by default. Input only allowed in the mail address format
- __Password__ field is empty by default. All characters entered in the field must be converted to asterisks
- __Sign In__ button is enabled
- __Registration__ link is enabled and routes to the registration form

![Auth](https://user-images.githubusercontent.com/50587976/98365751-887d3b80-203b-11eb-8a7e-ca6a150712bb.PNG)

#### Errors
Description | Result
--|--
Email address is empty and the user pressed Sign In button | This field is required
Incorrect Email address | Invalid Email adress
Password is empty and the user pressed Sign In button | This field is required
Incorrect Password | Invalid password


