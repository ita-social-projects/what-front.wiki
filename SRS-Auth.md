### Auth feature

#### Process
- Every user who wants to enter the system should log in by entering __Email address__ and __Password__
- The system checks if the user is already registered
- If the user's email address and password are correct, the user logged in and redirects to the homepage.
- Each user role has different functionality

#### Requirements
- __Email address__ field is empty by default. Input only allowed in the mail address format
- __Password__ field is empty by default. All characters entered the field must be converted to asterisks
- __Sign In__ button is enabled
- __Registration__ link is enabled and routes to the registration form
- __Loader__ is rendered while a request is sent to the server

![Auth](https://user-images.githubusercontent.com/50587976/98365751-887d3b80-203b-11eb-8a7e-ca6a150712bb.PNG)

![Auth](https://user-images.githubusercontent.com/47292994/101494259-c38ec980-396f-11eb-9ff4-a200a6650ef3.png)

![Auth](https://user-images.githubusercontent.com/47292994/101494492-15375400-3970-11eb-8d0f-a21232a127e6.png)

![Auth](https://user-images.githubusercontent.com/47292994/101495202-f2f20600-3970-11eb-98c2-dca9c5484977.png)

#### Errors
Description | Result
--|--
Email address is empty and the user pressed Sign In button | This field is required
Password is empty and the user pressed Sign In button | This field is required
Credentials are invalid | Request failed with a status code 401

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)