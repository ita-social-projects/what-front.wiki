### List of Courses Feature

#### Process
- All users can use this component
- This component shows a list of existing courses as rows or blocks
- After clicking on side bar's  tab **`courses`** - system will redirect the user to **List of Courses** feature
- The system sends a request to the server and if the request is successfully loaded, it shows **List of Courses**
- Until the courses are downloaded, instead of "List of course" component the loader is being shown
- Users, who can use this component, are able to reach the **_Course details_**
- From this component, Admin and Secretary have access to the **_Edit a course_** component
- From this component, Admin and Secretary have access to the **_Add a course_** component
- If the system has more than ten courses, the user can see pagination in right corner after header.\
*Pagination* duplicates also at the bottom part of screen.

#### Requirements
- User logged in as Admin, Secretary, Mentor, Student
   - Search field is empty by default, only a placeholder value is set. There is an available search by course name
- User logged in as Admin or Secretary
   - __Add a course__ button redirects to the **_Add a course_** component
   - __Edit__ icon in every card redirects to the **_Сourses tabs_** component. Active-tab(color of a tab is yellow) and relevant content is "Edit a course" 
   - __Details__ button in every card redirects to the **_Сourses tabs_** component. Active-tab and relevant content is "Course details" 

Courses list:

![image](https://user-images.githubusercontent.com/82518924/122248263-a31c6a80-ced0-11eb-836f-a38a7925f1c1.png)

![image](https://user-images.githubusercontent.com/83293693/134937520-dc7bd159-047c-48d9-bd28-dc5760264755.png)

![image](https://user-images.githubusercontent.com/81764858/142986520-06062211-b37e-4a6f-a96e-6ee8c1793b6f.png)


Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)