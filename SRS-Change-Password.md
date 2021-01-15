### Change Password

#### Process
- Any user has access to this component from the __My Profile__ feature by clicking the __Change Password__ button
- This feature allows the current user to change the password
- After clicking on the __Change Password__ button the system redirects the user to the change password feature

#### Requirements
- User must be logged in
- The __Email address__ field shows the email of the current user and the user can't change this field
- The __Current password__ field is empty by default. The user must enter his current password
- The __New password__ field is empty by default. the user can set a new password
- The __Confirm password__ field is empty by default. The user must confirm his new password
- __Save__ button is disabled if no changes have been made to the form. When the user makes changes in any field and the form is valid the Save button is active
- __Cancel__ button is enabled. Pressing the button the system will redirect the user to the __My Profile__ feature

![Change Password](https://user-images.githubusercontent.com/50587976/103355971-5676db80-4ab8-11eb-8975-76899e0642a5.png)
![Change Password adaptive](https://user-images.githubusercontent.com/50587976/103367118-f0488380-4acc-11eb-85ad-7d840d7b07c2.png)

#### Errors
Description | Result
--- | ---
__Current password__ | 
The current password field is empty and the user touched it | This field is required
The current password length smaller than 8 characters | Password has to be longer than 8 characters
The current password field must must contain at least one uppercase, one lowercase, whether Cyrylic or Latin,  one number and one special case character
__New password__ |
The current password field is filled and the new field is empty and the user touched it | This field is required
The current password field is empty and the new password field is empty and the user touched it | You should provide a new password
The current password field is filled and the new password field is filled with the same password | You should provide a new password
The current password length smaller than 8 characters | Password has to be longer than 8 characters
The current password field is filled in with inappropriate data | Password must must contain at least one uppercase, one lowercase, whether Cyrylic or Latin, one number and one special case character
__Confirm password__ |
The confirm password field is empty and the user touched it | This field is required
The confirm password field is filled and the new password field is empty | You should confirm your password
The confirm password field is filled and the new password field is filled with different passwords | You should confirm your password

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)