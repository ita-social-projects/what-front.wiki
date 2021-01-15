### Registration feature

#### Process
- Every user who wants to enter the system, first of all, should sign up by entering __First name__, __Last name__, __Email address__, __Password__ and __Confirm password__
- The system checks if the user with such email already exists
- If all fields are valid, the user will sign up and get a modal window with information about his account. By clicking on **"Ok"** system will redirect you to __Sign in__  component.
- Successful registered the user will be added to the list of unAssigned users(users without role).

#### Requirements
- __First name__ field is empty by default. Only letters.
- __Last name__ field is empty by default. Only letters.
- __Email address__ field is empty by default. Input only allowed in the mail address format.
- __Password__ field is empty by default. All characters entered the field must be converted to asterisks.
- __Confirm password__ field is empty by default. All characters entered the field must be matched with the password above.
- __Sign Un__ button is enabled
- __Sign In__ link is enabled and routes to the Sign In form
- __Loader__ is rendered while a request is sent to the server

![SignUp](https://user-images.githubusercontent.com/72501713/102546782-39f69e80-40c9-11eb-8271-c303e8f0e551.png)

![Successful SignUp](https://user-images.githubusercontent.com/72501713/102595694-16fbd700-4129-11eb-9d39-feef7ce7db84.png)

![image](https://user-images.githubusercontent.com/72501713/102553348-c60dc380-40d3-11eb-96b0-6f104794f0c8.png)

![SIGNUP_ERROR_SERVER](https://user-images.githubusercontent.com/72501713/102553707-59df8f80-40d4-11eb-8bf0-1dc666c526d3.png)

![SIGNUP_LOADING](https://user-images.githubusercontent.com/72501713/102553845-914e3c00-40d4-11eb-8dbf-d83e8f40eebf.png)

#### Errors 
Description | Result
--|--
If the user fills in any field for the first time and this value is not valid | Error will be shown only after the onBlur event
If the user fills in this field, not the first time | Error will be shown every time when the value is not valid 
The first name field | 
The first name field is empty and the user pressed Sign Up button or in case after the first event onBlur | This field is required
The first name field contains one letter | Too short
The first name field contains more than fifty letters | Too long
The first name starts or finished with whitespace or hyphen | Invalid first name
The first name field contains at least one symbol or number | Invalid first name
The last name field | 
The last name field is empty and the user pressed Sign Up button or in case after the first event onBlur | This field is required
The last name field contains one letter | Too short
The last name field contains more than fifty letters | Too long
The last name starts or finished with whitespace or hyphen | Invalid first name
The first name field contains at least one symbol (except for apostrophe) or number | Invalid first name
The email address field | 
The email address field is empty and the user pressed the Sign Up button or in case after the first event onBlur | This field is required
The email address field is filled by non-existent email | Invalid email address
The password field | 
The password field is empty and the user pressed Sign Up button or in case after the first event onBlur | This field is required
The password field contains less than six symbols | Password has to be longer than 6 characters
The confirm password field | 
The confirm password field is empty and the user pressed Sign Up button or in case after the first event onBlur | This field is required
The confirm password field is different than the password field above | You should confirm your password
The current password length smaller than 8 characters | Password has to be longer than 8 characters
The current password field is filled in with inappropriate data | Password must must contain at least one uppercase, one lowercase, whether Cyrylic or Latin, one number and one special case character
Credentials are invalid | Request failed with a status code 409

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)