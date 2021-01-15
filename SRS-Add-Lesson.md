### Add a lesson

#### Process
- Admin and Mentors have access to this component from _**List of Lessons**_
- This component allows adding lesson
- Clicking on button _**Add lesson**_  redirects to the _**Add Lesson component**_
- The system sends a request to the server and if all requests are successfully fulfilled, the form will be rendered
- While requests are pending, __Loader__ is rendered

#### Requirements for the Form
- All inputs are required
- There are two steps of Lesson Creation

1. Filling in **4** fields
   -  _**Lesson Theme**_. Cyrillic letters, Latin letters, upper, lower case are allowed. Numbers are restricted 
   -  _**Group Name**_ select list allows choosing group from the list of all groups
   -  _**Lesson date**_ field allows choosing lesson date. Valid date in format DD.MM.YYYY is required. The date can't start in the future
   - _**Mentors**_ field allows changing list of group's mentors. This field requires the email of the existing mentor. User can choose a name from the list of tips

![Init](https://user-images.githubusercontent.com/55295369/102102352-61810900-3e34-11eb-9f33-899c66ff8648.png)
![Errors](https://user-images.githubusercontent.com/55295369/102102465-84132200-3e34-11eb-9ae7-ce22c6e0b551.png)
![GroupsList](https://user-images.githubusercontent.com/55295369/102102665-c3417300-3e34-11eb-896a-413f8ab76f1c.png)

2. Filling in Class Register
   - **_Class Register_** can be opened only after choosing a group
   - Marks are unavailable when presence is false
   - Marks must be from 1 - 12
   - Students` names are clickable and redirect to the student`s details feature

![Init](https://user-images.githubusercontent.com/55295369/102102754-d8b69d00-3e34-11eb-9203-642c4ba6f864.png)
![pre+mark](https://user-images.githubusercontent.com/55295369/102102986-15829400-3e35-11eb-9f47-0e45b3657859.png)

#### General Info
- The Button __Cancel__ redirects user to a _**List of Lessons**_ feature
- Successful Adding redirects user to a _**List of Lessons**_ feature

#### Errors
Description | Result
--|--
The theme name field | 
The theme name field is empty |	This field is required
The theme name field contains one letter | Too short
The theme name field contains more than fifty letters |	Too long
The group name field | 
The group name field is empty |	This field is required
The group name field contains one letter | Too short
The group name field contains more than fifty letters |	Too long
The date/time field 
The date/time is tried to be chosen in the future date | The lesson cannot start in the future
Invalid data | invalid data
Server problems | server error

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)