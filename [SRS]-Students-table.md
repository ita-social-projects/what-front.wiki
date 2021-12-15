[WIP]
### Students table

#### Process
- This feature shows a list of all students registered in the system 
- **[Admin, Secretary, Mentors have access to this list]**

[EDIT] [Admin, Secretary, Mentor have access to this list]

- **[The system sends a request to the server and if the request is successfully loaded, the table of students will be displayed]**

[EDIT] [Admin, Secretary, Mentor initiate sending a request from the client to the server and if the response is successful, the table of students will be displayed]
 

- **[Admin, Secretary, Mentor can search for a particular student by name and surname ('name surname' string)]**

[EDIT] [Admin, Secretary, Mentor can search for a particular student by name and surname using __'Search'__ field]

- **[Admin, Secretaries, Mentors can reach the Student's details and Edit students features]**

[EDIT] [Admin, Secretary, Mentor can reach the Student's details and Edit students features]

- **[From this component Admin and Secretaries can reach the **_Add a student_** button]**

[EDIT]  [From this component Admin and Secretary can reach the **__'Add a student'__** button]

- **[User can sort students by any parameter (Name, Surname, Email, Number)]**

[EDIT]  [Admin, Secretary, Mentor can sort students by any parameter (Name, Surname, Email, ID)]


- **[User can view disabled students by switching "Disabled students" switch]**

[EDIT] [Admin, Secretary, Mentor can view disabled students by switching __'Disabled students'__ switch]


#### Requirements
- User must be logged in as Admin, Secretary, Mentor
- **[__Search__ field is empty by default]** 

[EDIT] [ __'Search'__ field is empty by default] 


- **["Student is not found" should be displayed if there is no student whose name and surname contains searched value]**

[EDIT]  [__"Student is not found"__ should be displayed if there is no student whose name and surname contains searched value]

- **[__Add a student__ button is enabled and redirects to **Add role** component]**

[EDIT] [__'Add a student'__ button is enabled and redirects to **"Add role"** component]

- **[__Add a student__ button should not be displayed if current user is mentor]**

[EDIT] [__'Add a student'__ button should not be displayed if current user is Mentor]

- **[__Edit__ icon on every card is enabled and redirects to **Edit students** component]**

[EDIT] [__'Edit'__ icon on every card is enabled and redirects to **"Edit students"** component]

- **[Table row click redirects to **Student Details** of particular student]**

[EDIT] [Table row click redirects to **"Student Details"** of particular student]

- **[__Loader__ is rendered while a request is sent to the server]**

[EDIT]  [__'Loader'__ is rendered while a request is sent to the server]

- **[__Disabled students__ switch should be inactive by default]**

[EDIT] [__'Disabled students'__ switch should be inactive by default]

- If the list contains more than 10 students, pagination should be displayed, otherwise pagination should be hidden
- **[The list should be sorted by student's number by default]**

[EDIT] [The list should be sorted by student's ID by default]

- Name, Surname, Email sorts by [Unicode](https://unicode-table.com/ru/#basic-latin) codes of symbols
- The arrow near the column head should be turned up if column sorted by ascending 
- **[After switching "Disabled students" sorting should reset]**

[EDIT] [After switching __'Disabled students'__ sorting should reset]


**[Active students:]**

[EDIT] [List view of active students:]



![image](https://user-images.githubusercontent.com/82518924/122245952-d52ccd00-cece-11eb-9e5d-6a5ad8e33f1e.png)

**[Disabled students:]**

[EDIT] [List view of disabled students:]



![image](https://user-images.githubusercontent.com/82518924/122246008-e249bc00-cece-11eb-8145-cea98399d5cc.png)

**[Blocks view students:]**

[EDIT] [Block view of disabled students:]


 

![image](https://user-images.githubusercontent.com/82518924/122246136-fab9d680-cece-11eb-9628-719d6b51b98a.png)

#### Errors
Description | Result
--|--
**[The search field is filled with a name that doesn't exist] | Student is not found**


[EDIT] [The __'Search'__ field is filled with a name that doesn't exist]



Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)


