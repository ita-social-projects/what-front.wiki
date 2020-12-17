### Auth feature

#### Process
- Every user who wants to enter the system firs of all should sign up by entering __First name__, __Last name__, __Email address__, __Password__ and __Confirm password__
- The system checks if the user with such email already exists
- If all fields are valid, the user will sign up and get modal window with information about his account. By clicking on **"Ok"** system will redirect you to __Sign in__  component.
- Successful registered user will be added to the list of unAssigned users(users without role).

#### Requirements
- __First name__ field is empty by default. Only letters.
- __Last name__ field is empty by default. Only letters.
- __Email address__ field is empty by default. Input only allowed in the mail address format.
- __Password__ field is empty by default. All characters entered the field must be converted to asterisks.
- __Confirm password__ field is empty by default. All characters entered the field must be match with password above.
- __Sign Un__ button is enabled
- __Sign In__ link is enabled and routes to the Sign In form
- __Loader__ is rendered while a request is sent to the server

![SignUp](https://user-images.githubusercontent.com/72501713/102546782-39f69e80-40c9-11eb-8271-c303e8f0e551.png)

![Successful SignUp](https://user-images.githubusercontent.com/72501713/102546789-3cf18f00-40c9-11eb-976a-da78721807e6.png)

![image](https://user-images.githubusercontent.com/72501713/102553348-c60dc380-40d3-11eb-96b0-6f104794f0c8.png)

![SIGNUP_ERROR_SERVER](https://user-images.githubusercontent.com/72501713/102553707-59df8f80-40d4-11eb-8bf0-1dc666c526d3.png)

![SIGNUP_LOADING](https://user-images.githubusercontent.com/72501713/102553845-914e3c00-40d4-11eb-8dbf-d83e8f40eebf.png)

#### Errors 
Description | Result
--|--
If the user fills in any field for the first time and this value is not valid | error will be shown only after onBlur event.
If the user fills in this field not the first time | error will be shown every time when value is not valid 
First name field is empty and the user pressed Sign Up button or in case after the first event onBlur | This field is required
Last name field is empty and the user pressed Sign Up button or in case after the first event onBlur | This field is required
First name field contains one letter | Too Short!
Last name field contains one letter | Too Short!
First name field contains more than fifty letters | Too Long!
Last name field contains more than fifty letters | Too Long!
First name field contains at least one symbol or number | Invalid first name
Last name field contains at least one symbol or number | Invalid Last name
Email address field is empty and the user pressed Sign Up button or in case after the first event onBlur | This field is required
Password field is empty and the user pressed Sign Up button or in case after the first event onBlur | This field is required
Confirm Password field is empty and the user pressed Sign Up button or in case after the first event onBlur | This field is required
Confirm Password field value is different than password above and the user pressed Sign Up button or in case after the first event onBlur | Password do not match
Credentials are invalid | Request failed with a status code 409

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)