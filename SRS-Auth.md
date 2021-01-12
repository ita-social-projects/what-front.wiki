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
- __Registration__ link is enabled and routes to the registration form
- __Loader__ is rendered while a request is sent to the server

![AUTH_](https://user-images.githubusercontent.com/72501713/102551358-67931600-40d0-11eb-842a-56fcb47379bb.png)

![AUTH_ERROR](https://user-images.githubusercontent.com/72501713/102551513-aaed8480-40d0-11eb-984f-808068437050.png)

![AUTH_ERROR_SERVER](https://user-images.githubusercontent.com/72501713/102551610-d53f4200-40d0-11eb-8cdf-9133f1381045.png)

![AUTH_LOADING](https://user-images.githubusercontent.com/72501713/102551708-015ac300-40d1-11eb-9728-a33e952d2d26.png)

#### Errors
Description | Result
--|--
The email address field is empty and the user pressed the Sign In button | This field is required 
The password field is empty and the user pressed Sign In button | This field is required
The email address field is filled by the wrong email | Invalid credentials
The password field is filled by the wrong password | Invalid credentials
Credentials are invalid | Request failed with a status code 401

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)