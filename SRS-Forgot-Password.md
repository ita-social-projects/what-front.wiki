### Forgot Password

#### Process
- Any user has access to this component from the Authorization by clicking the '**Forgot Password**' link
- This component allows the user to receive an email to reset an old password and create a new password
- After clicking on the '**Forgot Password**' link the system redirects the user to the '**Forgot Password**' page

#### Requirements
- The '**Email address**' field is empty by default. The user must enter an existing email in WHAT app (format example@example.com)
- '**Send**' button is disabled if the user has been left the field empty or entered invalid email address. '**Send**' button is active when the user enters a valid email.
- After entering an email and clicking '**Send**' button the user can see the **Loader** while the request is sending
- If the request was successful, the user can see a Modal Window with additional instructions to reset the password
- Click the '**Back**' button in Modal Window redirects the user to the '**Login**' page

![Forgot Password](https://user-images.githubusercontent.com/50587976/107052880-dc342800-67d6-11eb-8bf3-fb5d13d4466e.png)
![Forgot Password modal window](https://user-images.githubusercontent.com/50587976/107053179-36cd8400-67d7-11eb-99a1-0cb00ebfe64d.png)
![Forgot Password error](https://user-images.githubusercontent.com/34777494/143441547-1b2b851d-9701-42d8-b7d7-b958f20cb244.png)


#### Errors
Description | Result
--- | ---
The user clicked 'Email address' field and left it empty | The field is highlighted with red border and 'This field is required' red error message is displayed under 'Email address' field.
Entered not valid email to 'Email address' field | The field is highlighted with red border and 'Invalid email address' red error message is displayed under 'Email field' field.
'Email address' field is filled by the wrong email and click on 'Send' button | The field is highlighted with red border and 'Account with email "entered email" does not exist!' red error message is displayed under 'Send' button.

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)