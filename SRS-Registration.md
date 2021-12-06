[WIP]
### Registration feature

#### Process
- Every user who wants to enter the system, first of all, should sign up by entering __First name__, __Last name__, __Email address__, __Password__ and __Confirm password__

[EDIT]
- [Every user who wants to enter the system, first of all, should register by entering __First name__, __Last name__, __Email address__, __Password__ and __Confirm password__.]


- The system checks if the user with such email already exists
- If all fields are valid, the user will sign up and get a modal window with information about his account. By clicking on **"Ok"** system will redirect you to __Sign in__  component.

[EDIT]
- [If all fields are field with valid data, the user is registered and gets a modal window with information about his account. By clicking on **"Ok"** button, the system will redirect you to __Log in__  component.]
- Successful registered the user will be added to the list of unAssigned users (users without role).

#### Requirements
- __First name__ field is empty by default. Only letters. 

[EDIT]

- [__First name__ field is empty by default and accepts 2-50 alphabetic symbols. If the__First name__ field is field with invalid data, the fild is highlighed in red and 'This field is required'error message is displayed.]

- __Last name__ field is empty by default. Only letters.

[EDIT]
- [__Last name__ field is empty by default and accepts 2-50 alphabetic symbols.]

- __Email address__ field is empty by default. Input only allowed in the mail address format.
- __Password__ field is empty by default. All characters entered the field must be converted to asterisks.

[EDIT]
- __["Password"__ field is empty by default and shall contain 8-16 symbols including at least one uppercase, one lowercase, one number, and one special symbol (!@#$%^&*()_+-=). All characters entered in the field must be converted to asterisks.]

- __Confirm password__ field is empty by default. All characters entered the field must be matched with the password above.

[EDIT]

- [__"Confirm password"__ field is empty by default. All characters entered in the field must be matched with the password above.]

- __Sign Un__ button is enabled

[EDIT] _[as in Auth module]_
- [__"Registration"__ button is enabled and routes to the __Registration__ form.]

- __Sign In__ link is enabled and routes to the Sign In form

[EDIT] _[as in Auth module]_
- [__"Log In"__ link is enabled and routes to the "Log In" form.]

[CREATE]
- [All the fields of the 'Registration' form contain corresponding placeholders.]
- [If the user fills all the required fields with valid data, the message about successful registration is displayed.]
- [If the required field (s) is left empty, this field (s) is highlighted with red border and "This field is required' message is displayed under each empty field of the 'Registration' form.]

- __Loader__ is rendered while a request is sent to the server

<img src="https://user-images.githubusercontent.com/30880200/122300721-5f455780-cf08-11eb-9c89-d0d1928e9eeb.png" alt="SignUp" width="500"/>

![Successful SignUp](https://user-images.githubusercontent.com/72501713/102595694-16fbd700-4129-11eb-9d39-feef7ce7db84.png)

<img src="https://user-images.githubusercontent.com/30880200/122300902-a59ab680-cf08-11eb-85c1-83a7437bec4f.png" alt="ReqFields" width="500"/>

<img src="https://user-images.githubusercontent.com/30880200/122301327-383b5580-cf09-11eb-81db-ddf4d9d650b4.png" alt="SIGNUP_ERROR_SERVER" width="500"/>

<img src="https://user-images.githubusercontent.com/30880200/122301271-1e017780-cf09-11eb-9770-7baab136d442.png" alt="SIGNUP_LOADING" width="500"/>

#### Errors 
Description | Result
--|--
If the user fills in any field for the first time and this value is not valid | Error will be shown only after the onBlur event
If the user fills in this field, not the first time | Error will be shown every time when the value is not valid 
**The first name field** | 
The first name field is empty and the user pressed Sign Up button or in case after the first event onBlur | This field is required [EDIT: The field is highlighted with red border and "This field is required' message is displayed.]
The first name field contains one letter | Too short [EDIT: 'This field accepts 2-50 alphabetic symbols' error message.]
The first name field contains more than fifty letters | Too long [EDIT: 'This field accepts 2-50 alphabetic symbols' error message.]
The first name starts or finished with whitespace or hyphen | Invalid first name [EDIT: 'This field accepts only alphabetic symbols' error message.]
The first name field contains at least one symbol or number | Invalid first name [EDIT: 'This field accepts only alphabetic symbols' error message.]
**The last name field** | 
The last name field is empty and the user pressed Sign Up button or in case after the first event onBlur | This field is required [EDIT: The field is highlighted with red border and "This field is required' message is displayed.]
The last name field contains one letter | Too short [EDIT: 'This field accepts 2-50 alphabetic symbols and apostrophe' error message.]
The last name field contains more than fifty letters | Too long [EDIT: 'This field accepts 2-50 alphabetic symbols and apostrophe' error message.]
The last name starts or finished with whitespace or hyphen | Invalid first name [EDIT: 'This field accepts only alphabetic symbols and apostrophe' error message.]
The first name field contains at least one symbol (except for apostrophe) or number | Invalid first name [EDIT: 'This field accepts only alphabetic symbols and apostrophe' error message.]
**The email address field** | 
The email address field is empty and the user pressed the Sign Up button or in case after the first event onBlur | This field is required [EDIT: The field is highlighted with red border and "This field is required' message is displayed.]
The email address field is filled by non-existent email | Invalid email address
**The password field** | 
The password field is empty and the user pressed Sign Up button or in case after the first event onBlur | This field is required [EDIT: The field is highlighted with red border and "This field is required' message is displayed.]
The password field length smaller than 8 characters | Password must contain at least 8 characters [EDIT: 'Password must contain 8-16 symbols, one uppercase letter, one lowercase letter, one number and one special symbol (!@#$%^&*()_+-=)' message is displayed.]
The password field length larger than 16 characters | Password must contain 16 characters maximum [EDIT: 'Password must contain 8-16 symbols, one uppercase letter, one lowercase letter, one number and one special symbol (!@#$%^&*()_+-=)' message is displayed.]
The password field is filled in with inappropriate data | Password must contain at least one uppercase, one lowercase, one number and one special symbol (!@#$%^&*()_+-=) [EDIT: 'Password must contain 8-16 symbols, one uppercase letter, one lowercase letter, one number and one special symbol (!@#$%^&*()_+-=)' message is displayed.]
**The confirm password field**| 
The confirm password field is empty and the user pressed Sign Up button or in case after the first event onBlur [EDIT: The confirm password field is empty and the user pressed 'Registration' button or in case after the first event onBlur| This field is required [EDIT: Field is highlighted with red border and "This field is required' message is displayed.]
The confirm password field is different than the password field above | You should confirm your password [EDIT: 'Passwords do not match' message is displayed.] 
Credentials are invalid [DELETE: Credentials are invalid]| Request failed with a status code 409 [DELETE: Request failed with a status code 409]

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)