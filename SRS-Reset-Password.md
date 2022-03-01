### Reset Password

[WIP]

#### Process
- Any user has access to this component after successfully sending a request in '**Forgot Password**' page and follow the link from an email
- '**Reset Password**' page allows the user to reset old password and to create a new password
- After clicking on the link from an email the user will follow the '**Reset Password**' page

#### Requirements
- '**Email address**' field is empty by default. The user must enter an existing email in WHAT app (format example@example.com)
- '**New password**' field is empty by default. The user can set a new password. Password must contain not less than 8 characters and not more than 16 characters. Password must contain at least one uppercase, one lowercase, one number and one special symbol (!@#$%^&*()_+-=)
- '**Confirm Password**' field is empty by default. The user must confirm his new password
- '**Confirm**' button is disabled if no changes have been made to the form or if the form is not valid
- User can see **Loader** while the request is sending after filling out form and clicking '**Confirm**' button
- If the request was successful, the user can see Modal Window with congratulation message that a new password was created
- Click '**Back**' button in Modal Window redirects user to '**Login**' page
- Click '**X**' button in Modal Window redirects user to '**Login**' page

![Reset Password](https://user-images.githubusercontent.com/50587976/107053404-6f6d5d80-67d7-11eb-92ce-1cf9fee98308.png)
![Reset Password modal window](https://user-images.githubusercontent.com/50587976/107053360-641a3200-67d7-11eb-8249-f804cce83f15.png)

#### Errors
Description | Result
--- | ---
**'Email address' field** | 
The user click 'Email address' field and left it empty | The field is highlighted with red border and 'This field is required' red error message is displayed under 'Email address' field.
Entered not valid email to 'Email address' field | The field is highlighted with red border and 'Invalid email address' red error message is displayed under 'Email address' field.
**'New password' field** |
The user click on 'New password' field and left it empty | The field is highlighted with red border and 'This field is required' red error message is displayed under 'New password' field.
The length of the entered password smaller than 8 characters | The field is highlighted with red border and 'Password must contain at least 8 characters' red error message is displayed under 'New password' field.
The length of entered password larger than 16 characters | The field is highlighted with red border and 'Password must contain 16 characters maximum' red error message is displayed under 'New password' field.
The entered password field is filled in with inappropriate data | The field is highlighted with red border and 'Password must contain at least one uppercase, one lowercase, one number and one special symbol (!@#$%^&*()_+-=)' red error message is displayed under 'New password' field.
**'Confirm password' field**| 
The user click on 'Confirm password' field and left it empty | The field is highlighted with red border and 'This field is required' red error message is displayed under 'Confirm password' field.
'Confirm password' field is filled and 'New password' field is empty | The field is highlighted with red border and 'You should confirm your password' red error message is displayed under 'Confirm password' field.
'Confirm password' field is filled and 'New password' field is filled with different passwords | The field is highlighted with red border and 'You should confirm your password' red error message is displayed under 'Confirm password' field.

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)