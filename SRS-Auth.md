[WIP]
### Auth feature

#### Process
- Every user who wants to enter the system should log in by entering __Email address__ and __Password__ used during registration.
- __‘Login’__ page will be available to user after he is assigned the role.
- The system checks if the user is already registered.
- If the user's __Email address__ and __Password__ are correct, the user is logged in and redirects to the homepage.
- Each user role has different functionality.

#### Requirements
- __'Email address'__ field is empty by default. Input only allowed in the email address format  example@mail.com
- __'Password'__ field is empty by default. All characters entered the field must be converted to asterisks.
- __'Sign In'__ button is enabled.
- __'Forgot Password'__ link is enabled and in future routes to __'Forgot password'__ component.
- __'Registration'__ link is enabled and routes to the __'Registration'__ page.
-  All the fields of the __'Login'__ page contain corresponding placeholders.
-  If the required field (s) is left empty, this field (s) is highlighted with red border. "This field is required' error message red color is displayed under each empty field of the __'Login'__ page.

- __Loader__ is rendered while a request is sent to the server.

![Auth](https://user-images.githubusercontent.com/50587976/105747065-f48b8380-5f48-11eb-9350-ad83d24834a4.png)

![Auth adaptive](https://user-images.githubusercontent.com/50587976/105747135-0ec56180-5f49-11eb-9bee-a66697c5cc36.png)


[NOTE the fields are not marked as required]

[NOTE: There is a "Lock" sing on the 'Email' field on both mock-ups. ]
#### Errors
Description | Result
--|--
The email address field is empty and the user pressed the Sign In button [EDIT: Log In button] | This field is required [EDIT: The field is highlighted with red border and "This field is required' message is displayed.]
The password field is empty and the user pressed Sign In button [EDIT: Log In button]| This field is required [EDIT: The field is highlighted with red border and "This field is required' message is displayed.]
The email address field is filled by the wrong email | Invalid credentials [EDIT: 'Invalid email or password' error message is displayed.]
The password field is filled by the wrong password | Invalid credentials EDIT: 'Invalid email or password' error message is displayed.]
Credentials are invalid | Request failed with a status code 401 [EDIT: 'Invalid email or password' error message is displayed.]

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)