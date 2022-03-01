### Reset Password

[WIP]

#### Process
- Any user has access to this component after successfully sending a request in '**Forgot Password**' page and follow the link from an email
- '**Reset Password**' page allows the user to reset old password and to create a new password
- After clicking on the link from an email the user will follow the '**Reset Password**' page

#### Requirements
- '**Email address**' field is empty by default. The user must enter an email
- '**New password**' field is empty by default. The user can set a new password
- '**Confirm Password**' field is empty by default. The user must confirm his new password
- '**Confirm**' button is disabled if no changes have been made to the form or if the form is not valid
- User can see **Loader** while the request is sending after filling out form and clicking '**Confirm**' button
- If the request was successful, the user can see Modal Window with congratulation message that a new password was created
- Click '**Back**' button in Modal Window redirects user to '**Login**' page
- Click '**X**' button in Modal Window redirects user to '**Login**' page]

![Reset Password](https://user-images.githubusercontent.com/50587976/107053404-6f6d5d80-67d7-11eb-92ce-1cf9fee98308.png)
![Reset Password modal window](https://user-images.githubusercontent.com/50587976/107053360-641a3200-67d7-11eb-8249-f804cce83f15.png)

#### Errors
Description | Result
--- | ---
Email address field | 
The user touched the email address field and left it empty | This field is required
Entered not valid email to the email address field | Invalid email address
New password field |
The user touched the New password field and left it empty | This field is required
The entered password length smaller than 8 characters | Password must contain at least 8 characters
The entered password length larger than 16 characters | Password must contain 16 characters maximum
The entered password field is filled in with inappropriate data | Password must contain at least one uppercase, one lowercase, one number and one special symbol (!@#$%^&*()_+-=)
Confirm password | 
The user touched the Confirm password field and left it empty | This field is required
The confirm password field is filled and the new password field is empty | You should confirm your password
The confirm password field is filled and the new password field is filled with different passwords | You should confirm your password

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)