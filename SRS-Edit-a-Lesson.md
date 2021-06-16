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
   - Marks are unavailable when presence is false. The mark field is empty when presence is false.
   - When the presence is true, the mark field may be empty or contain the mark.
   - Marks must must be in the range 1 - 12
   - Students` names are clickable and redirect to the student's details feature

_Init_
![Init](https://user-images.githubusercontent.com/62800248/121659299-d616c680-caaa-11eb-8afb-5428f19c2cdf.png)

_Changed_
<img width="937" alt="Edit-lesson-chenges" src="https://user-images.githubusercontent.com/62800248/121661727-2db63180-caad-11eb-8374-9b43f0d0f9e7.png">

_Result_
![result](https://user-images.githubusercontent.com/62800248/121662497-14fa4b80-caae-11eb-926a-0af95b2fdd72.png)

#### General Info
- The Button __Cancel__ redirects user to a _**List of Lessons**_ feature.
- Successful Editing redirects user to a _**List of Lessons**_ feature.

#### Errors
Description | Result
--|--
Invalid data | invalid data
Server problems | server error

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)