### Edit a lesson

#### Process
- Admin and Mentors have access to this component from _**List of Lessons**_
- Clicking on icon _**Edit**_  redirects to the _**Edit Lesson Feature**_
- The system sends a request to the server and if all requests are successfully fulfilled, the form will be rendered with default info
- While requests are pending, __Loader__ is rendered

1. Editing **3** fields
   - _**Lesson Theme**_. Cyrillic letters, Latin letters, upper, lower case are allowed. Numbers are restricted 
   - _**Group Name**_ can not be changed
   - _**Lesson date**_ field allows changing lesson date. Valid date in format DD.MM.YYYY is required
2. Editing Class Register
   - Marks are unavaliable when presence is false
   - Marks must be from 1 - 12
   - Students` names are clickable and redirect to the student's details feature
![image](https://user-images.githubusercontent.com/62800248/121659299-d616c680-caaa-11eb-8afb-5428f19c2cdf.png)
<**![Init](https://user-images.githubusercontent.com/55295369/102823706-180c5d00-43e4-11eb-9eb2-c340d794a9a9.png)**>
![changed](https://user-images.githubusercontent.com/55295369/102823868-602b7f80-43e4-11eb-9580-7a41c5e51ec7.png)
![result](https://user-images.githubusercontent.com/55295369/102823918-7c2f2100-43e4-11eb-8396-f3a8a8224cae.png)

#### General Info
- The Button __Cancel__ redirects user to a _**List of Lessons**_ feature.
- Successful Editing redirects user to a _**List of Lessons**_ feature.

#### Errors
Description | Result
--|--
Invalid data | invalid data
Server problems | server error

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)