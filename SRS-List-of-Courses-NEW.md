### List of Courses Feature

#### Process
- All users can use this component
- This component shows a list of existing courses
- After clicking on side bar's  tab **`courses`** - system will redirect the user to **List of Courses** feature
- The system sends a request to the server and if the request is successfully loaded, it shows **List of Courses**
- Until the courses are downloaded, instead of "List of course" component the loader is being shown
- Users, who can use this component, are able to reach the **_Course details_**
- From this component, Admin and Secretary have access to the **_Edit a course_** component
- From this component, Admin and Secretary have access to the **_Add a course_** component
- If the system has more than twelve courses, the user can see pagination at the bottom of the screen

#### Requirements
- User logged in as Admin, Secretary, Mentor, Student
   - Search field is empty by default, only a placeholder value is set. There is an available search by course name
- User logged in as Admin or Secretary
   - __Add a course__ button redirects to the **_Add a course_** component
   - __Edit__ icon in every card redirects to the **_Сourses tabs_** component. Active-tab(color of a tab is yellow) and relevant content is "Edit a course" 
   - __Details__ button in every card redirects to the **_Сourses tabs_** component. Active-tab and relevant content is "Course details" 



Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)