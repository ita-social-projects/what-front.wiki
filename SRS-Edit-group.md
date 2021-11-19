### Edit group


#### Process
- Admin, Secretary, Mentor have access to this component from _**List of Groups**_
- This feature allows editing details of a particular group
- After clicking on icon _**Edit**_ - system will redirect the user to __Group Tabs__ component with an active Tab (_tab color: shiny greenish blue_) __Edit Group__ and relevant content
- The system sends a request to the server and if all requests are successfully fulfilled, the form will be rendered with current field values
- While requests are pending, __Loader__ is rendered
- __Not Found__ component will be rendered if the group with current ID doesn't exist

#### Requirements for the Form
- User is able to edit all fields in the form
- There are **6** fields in the form with accordant validation in each of them:
   - _**Group name**_ field allows changing the group name. Cyrillic letters, Latin letters, upper, lower case, numbers, underscore, hyphen are allowed
   - _**Course**_ select list allows choosing group course from the list of all courses
   - _**Start date**_ field allows changing group starting date. Valid date in format DD.MM.YYYY is required
   - _**Finish date**_ field allows changing group finishing date 
      - Valid date in format DD.MM.YYYY is required
      - Date value should be bigger than start date value
   - _**Mentors**_ field allows changing list of group's mentors
      - This field requires string in format "firstName lastName" of the existing mentor
      -  User can choose a name from the list of tips
      - Click on Button "+" provokes adding mentor to the list of group mentors
      - Click on the symbol "X" near the mentor's name provokes removing the mentor from the list of group mentors
   - _**Students**_ field allows changing list of group's students
      - This field requires string in format "firstName lastName" of the existing student
      - User can choose a name from the list of tips
      - Click on Button "+" provokes adding a student to the list of group students
      - Click on the symbol "X" near the student's name provokes removing the student from the list of group students
 
![Group editing](https://github.com/Vovan1608/screenshorts-for-what-project/blob/main/SRS%20Edit%20Mentor%20details.png)
![Group editing](https://user-images.githubusercontent.com/47292994/102237590-7bd2e980-3efd-11eb-89f7-fcd2d6661623.png)
![Group editing](https://user-images.githubusercontent.com/47292994/102237626-87beab80-3efd-11eb-95b5-def78e6075e4.png)

#### General Requirements 
- User must be logged in as Secretary or Admin
- The Button __Arrow__, which is shown as an icon and located next to the left of the first tab, is enabled and redirects us to the previous component(_**List of Groups**_)
- Clicking on the __Groups__ Tab - this tab becomes active and shows us relevant content
- The Reset button is disabled if the form is loaded and no changes have been made to the form. When the user makes changes in any field the Clear button is active
- The Save button is disabled if no changes have been made to the form. When the user makes changes in any field and the form is valid the Save button is active

#### Errors
Description | Result
--|--
The group name filed | 
The group name field is empty |	This field is required
The group name field contains one letter | Too short
The group name field contains more than fifty letters |	Too long

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)