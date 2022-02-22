[WIP]

### Start Group


#### Process
- Admin, Secretary, Mentor have access to this component from _**List of Groups**_
- This feature allows add a new group

[EDIT]
- [This feature allows adding a new group]

- After clicking '_**Add**_' icon - system will redirect the user to __form to adding__ 
- The system sends a request to the server and if all requests are successfully fulfilled, the form will be rendered with current field values
- While requests are pending, __Loader__ is rendered
- If user had had errors or had successful adding of group, user would see an alert with message

[EDIT]

- [If user had had errors or had successfully added a group, user would see an alert with message]

#### Requirements for the Form
- User is able to fill all fields in the form
- There are **6** fields in the form with accordant validation in each of them:
   - '_**Group name**_' field allows adding the group name. Cyrillic letters, Latin letters, upper, lower case, numbers, underscore, hyphen, space are allowed

[EDIT]

- ['_**Group name**_' field allows adding the group name. Cyrillic letters, Latin letters, upper, lower case, numbers, underscore, hyphen, space are allowed. The length of the '_**Group name**_' of 2-50 characters is allowed]


   - '_**Course**_' select list allows choosing group course from the list of all courses
   - '_**Start date**_' field allows adding group starting date. Valid date in format DD.MM.YYYY is required
   - '_**Finish date**_' field allows adding group finishing date 
      - Valid date in format DD.MM.YYYY is required
      - Finish date value should be bigger than start date value
   - '_**Mentors**_' field allows adding list of group's mentors
      - This field requires string in format "firstName lastName email" of the existing mentor
      - User can choose a name from the list of tips
      - Clicking "+" button provokes adding mentor to the list of group mentors
      - Clicking the "X" symbol near the mentor's name provokes removing the mentor from the list of group mentors
      - After user have clicked the "+" symbol near the mentor's name, the 'Mentors' field must be cleaned
   - '_**Students**_' field allows changing list of group's students
      - This field requires string in format "firstName lastName email" of the existing student
      - User can choose a name from the list of tips
      - Clicking "+" button provokes adding a student to the list of group students
      - After user have clicked the "+" button near the student's name, the 'Student' field must be cleaned
      - Clicking the "X" symbol near the student's name provokes removing the student from the list of group students
 
![image](https://user-images.githubusercontent.com/31963187/105112298-c7b41800-5ad3-11eb-8d68-d6fd0e6400df.png)

![image](https://user-images.githubusercontent.com/31963187/105112324-d69aca80-5ad3-11eb-9270-53c28036316d.png)

![image](https://user-images.githubusercontent.com/31963187/105112407-0518a580-5ad4-11eb-8746-e94e1bf28178.png)

![image](https://user-images.githubusercontent.com/31963187/105112566-5c1e7a80-5ad4-11eb-90b3-2886ed222a3b.png)

#### General Requirements 
- User must be logged in as Secretary or Admin
- The 'Clear all' button is disabled if the form is loaded and no changes have been made to the form. When the user makes changes in any field the 'Clear all' button is active
- The 'Create' button is disabled if no changes have been made to the form. When the user makes changes in any field and the form is valid the 'Create' button is active. Successful creating of new group redirects user to a 'List of Groups' feature

#### Errors
Description | Result
--|--
The group name filed | 
The group name field is empty |	This field is required
The group name field contains one letter | Too short
The group name field contains more than fifty letters |	Too long

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)