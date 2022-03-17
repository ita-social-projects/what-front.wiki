### Change Password

#### Process
- Any user has access to this component from the __My Profile__ feature by clicking the __Change Password__ button
- This feature allows the current user to change the password
- After clicking on the __Change Password__ button the system redirects the user to the change password feature

#### Requirements
- User must be logged in as an Admin, Secretary, Mentor, Student
- The __Email address__ field shows the email of the current user and the user can't change this field
- The __Current password__ field is empty by default. The user must enter his current password
- The __New password__ field is empty by default. The user can set a new password. Password must contain not less than 8 characters and not more than 16 characters. Password must contain at least one uppercase, one lowercase, one number and one special symbol (!@#$%^&*()_+-=)
- The __Confirm password__ field is empty by default. The user must confirm his new password
- __Save__ button is disabled if no changes have been made to the form. When the user makes changes in any field and the form is valid the Save button is active
- __Cancel__ button is enabled. Pressing the button the system will redirect the user to the __My Profile__ feature

![Change Password](https://user-images.githubusercontent.com/58218838/142774137-829cf312-26b4-4ff0-aa58-e4ad5af98899.png)
![Change Password adaptive](https://user-images.githubusercontent.com/58218838/142774270-412ab24d-ff88-42a5-b159-4f0da4fb8999.jpg)
![Change Password adaptive](https://user-images.githubusercontent.com/58218838/142774288-8b72f92a-e9f8-4691-8b8a-4e5873e90f0b.jpg)

#### Errors
Description | Result
--- | ---
__'Current password' field__ | 
'Current password' field is empty and the user click on it | The field is highlighted with red border and 'This field is required' red error message is displayed under 'Current password' field.
__'New password' field__ |
'Current password' field is filled and 'New password' field is empty and the user click on it | The field is highlighted with red border and 'This field is required' red error message is displayed under 'New password' field.
'Current password' field is empty and 'New password' field is empty and the user click on it | The field is highlighted with red border and 'You should provide a new password' red error message is displayed under 'New password' field.
'Current password' field is filled and 'New password' field is filled with the same password | The field is highlighted with red border and 'You should provide a new password' red error message is displayed under 'New password' field.
The current password length is smaller than 8 characters | The field is highlighted with red border and 'Password must contain at least 8 characters' red error message is displayed under 'New password' field.
'Current password' field is filled in with inappropriate data | The field is highlighted with red border and 'Password must contain at least one uppercase, one lowercase, one number and one special symbol (!@#$%^&*()_+-=) ' red error message is displayed under 'New password' field.
__'Confirm password' field__ |
'Confirm password' field is empty and the user click on it | The field is highlighted with red border and 'This field is required' red error message is displayed under 'Confirm password' field.
'Confirm password' field is filled and 'New password' field is empty | The field is highlighted with red border and 'You should confirm your password' red error message is displayed under 'Confirm password' field.
'Confirm password' field is filled and 'New password' field is filled with different passwords | The field is highlighted with red border and 'You should confirm your password' red error message is displayed under 'Confirm password' field.

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)