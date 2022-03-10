### Edit group


#### Process
- Admin, Secretary, Mentor have access to this component from _**List of Groups**_
- This feature allows editing details of a particular group
- After clicking '_**Edit**_' icon - system will redirect the user to '__Group Tabs__' component with an active Tab (_tab color: shiny greenish blue_) '__Edit Group__' and relevant content
- The system sends a request to the server and if all requests are successfully fulfilled, the form will be rendered with current field values
- While requests are pending, __Loader__ is rendered
- '__Not Found__' component will be rendered if the group with current ID doesn't exist

#### Requirements for the Form
- User is able to edit all fields in the form
- There are **6** fields in the form with accordant validation in each of them:
   - '_**Group name**_' field allows changing the group name. Cyrillic letters, Latin letters, upper, lower case, numbers, underscore, hyphen, space are allowed. The length of the 'Group name' field of 2-50 characters is allowed
   - '_**Course**_' select list allows choosing group course from the list of all courses
   - '_**Start date**_' field allows changing group starting date. Valid date in format DD.MM.YYYY is required
   - '_**Finish date**_' field allows changing group finishing date 
      - Valid date in 'DD.MM.YYYY' format is required
      - Date value should be bigger than start date value
   - '_**Mentors**_' field allows changing list of group's mentors
      - This field requires string in "firstName lastName" format of the existing mentor
      -  User can choose a name from the list of tips
      - Clicking "+" button provokes adding mentor to the list of group mentors
      - Clicking the "X" symbol near the mentor's name provokes removing the mentor from the list of group mentors
   - '_**Students**_' field allows changing list of group's students
      - This field requires string in "firstName lastName" format of the existing student
      - User can choose a name from the list of tips
      - Clicking "+" button provokes adding a student to the list of group students
      - Clicking the "X" symbol near the student's name provokes removing the student from the list of group students
 
![Group editing](https://github.com/Vovan1608/screenshorts-for-what-project/blob/main/SRS%20Edit%20group.png)
![Group editing](https://github.com/Vovan1608/screenshorts-for-what-project/blob/main/SRS%20Edit%20group%20Mentor%20not%20found.png)

#### General Requirements 
- User must be logged in as Secretary or Admin
- The '__Back Arrow__' button, which is shown as an icon and located next to the left of the first tab, is enabled and redirects us to the previous component(_**List of Groups**_)
- Clicking the '__Groups__' Tab - this tab becomes active and shows us relevant content
- The 'Reset' button is disabled if the form is loaded and no changes have been made to the form. When the user makes changes in any field the 'Clear' button is active
- By clicking the 'Reset' button all input values return to their initial state.
- The 'Save' button is disabled if no changes have been made to the form. When the user makes changes in any field and the form is valid the 'Save' button is active

#### Errors
Description | Result
--|--
The group name filed | 
The group name field is empty |	This field is required
The group name field contains one letter | Too short
The group name field contains more than fifty letters |	Too long

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)