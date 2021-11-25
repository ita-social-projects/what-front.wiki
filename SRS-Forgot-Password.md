### Forgot Password

#### Process
- Any user has access to this component from the Authorization by clicking the Forgot Password link
- This component allows the user to create a new password
- After clicking on the Forgot Password link the system redirects the user to the Forgot Password component

#### Requirements
- The Email address field is empty by default. The user must enter an email
- Send button is disabled if no changes have been made to the form. When the user enters an email and the field is valid the Send button is active
- Enters an email and pressing send button the user can see the loader while the request is sending
- If the request was successful, the user can see a modal window with additional instructions to reset the password
- Pressing the Back button in Model Window redirects the user to the Auth component

![Forgot Password](https://user-images.githubusercontent.com/50587976/107052880-dc342800-67d6-11eb-8bf3-fb5d13d4466e.png)
![Forgot Password modal window](https://user-images.githubusercontent.com/50587976/107053179-36cd8400-67d7-11eb-99a1-0cb00ebfe64d.png)
![Forgot Password error](https://user-images.githubusercontent.com/34777494/143441547-1b2b851d-9701-42d8-b7d7-b958f20cb244.png)


#### Errors
Description | Result
--- | ---
The user touched the email address field and left it empty | This field is required
Entered not valid email to the email address field | Invalid email address
The email address field is filled by the wrong email and pressed Send button | Account with email "entered email" does not exist!

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)