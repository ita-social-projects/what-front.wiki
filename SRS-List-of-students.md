[WIP]

### List of Students


#### Process
- This feature shows a list of all students registered in the system 
- **[Admin, Secretaries, Mentors access this list]**

[EDIT] [Admin, Secretary, Mentor have access to this list]
- The system sends a request to the server and if the request is successfully loaded, it shows cards or a list of all students
- Admin, Secretary, Mentor can search for a particular student by name
- [From this component, Admin, Secretaries, Mentors can reach the **Student's details** and **Edit students** features]

[EDIT] [From this component, Admin, Secretary, Mentor can reach the **Student's details** and **Edit students** features]
- [From this component Admin and Secretaries can reach the **_Add a student_** button]

[EDIT] [From this component Admin and Secretary can reach the **'Add a student'** button] 

#### Requirements
- User must be logged in as Admin, Secretary, Mentor
-  [The __Search__ field is empty by default]

[EDIT] [The __'Search'__ field is empty by default] 
- [__Add a student__ button is enabled]

[EDIT] [__'Add a student'__ button is enabled]
- [__Edit__ icon on every card is enabled]

[EDIT] [__'Edit'__ icon on every card is enabled]
- [__Details__ button on every card is enabled]

[EDIT] [__'Details'__ button on every card is enabled]
- __Loader__ is rendered while a request is sent to the server
- [There are options to view the list of students: by list or by cards]

[EDIT] [There are two options to view the list of students: by list or by cards]
- After clicking the checkbox **"Disabled students"** shows a list of students who are not assigned to any lessons or groups
- After clicking on the drop-down menu **"Rows"**, you can choose how many students will be displayed on the page
- If the system has more than nine students, the user can see pagination at the bottom and at the top of the screen
- [After clicking in every card redirects to the **Student details** component]

[EDIT] [After clicking in every card redirects to the **"Student details"** component]
- [The table includes 4 columns, which are headed with 4 headings name: Name, Surname, Email, Edit. Each column has sorting options by alphabet (except Edit)]

[EDIT] [The table includes 4 columns, which are headed with 4 headings name: **Name, Surname, Email, Edit**. Each column has sorting options by alphabet (except Edit)]

List view of students:

![image](https://user-images.githubusercontent.com/82518924/122246351-25a42a80-cecf-11eb-897e-4ff2f5880fdd.png)

Block view of students:

![image](https://user-images.githubusercontent.com/82518924/122246476-3d7bae80-cecf-11eb-9624-82f83ece92b6.png)

#### Errors
Description | Result
--|--
The search field is filled with a name that doesn't exist | Student is not found

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)