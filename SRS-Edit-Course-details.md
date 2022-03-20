### Edit Course details

#### Process
- Admin and Secretary have access to this component from List of Courses
- This component allows us to edit details of a specific course, which we get by course ID
- After clicking on __icon__ edit details - system will redirect the user to __Courses Tabs__ component with active Tab (_tab color: yellow_) __Edit course details__ and relevant content
- The system sends a request to the server and if the request is successfully loaded, it will show us Courses Tabs
- __Not Found__ component will be rendered if course with current ID doesn't exist

#### Requirements
- User logged in as Admin or Secretary
- Until the courses are downloaded, inside "Edit course details" component the loader is being shown
- The Button __arrow__, to the left of the first tab, is enabled and redirects us to the previous component (List of Courses)
- After clicking on "__Save__" button, we send a request and during this time this button is disabled. If request is successful, system will redirect the user to the __List of Courses__. "The course has been successfully edited" message is displayed. If request is failed the user keeps staying in this component and the button becomes enabled. Error message is displayed under "Course name" field. "Course name" field is highlighted in red. 
- "Reset button" is disabled by default. By clicking on "__Reset__" button we return all inputs values to their initial state 
- Clicking on __Сourse details__ Tab - this tab becomes active and shows us relevant content
- If user is on __Course details__ Tab and refreshes page, system will make __Edit course details__Tab an active tab
- "Course name" field contains course name with current ID
- **Course name** field allows to change and update the course's name. This field requires to put in whether Latin letters, Cyrillic letters in upper or lower case, spaces between words, numbers or all of them
- "Clear" button is enabled by default. When user makes changes in any field "Clear" button becomes disabled
- "Save" button is disabled if no changes have been made to the form. When the user makes changes in any field and the form is valid, "Save" button becomes active

![Edit Course Loading](https://user-images.githubusercontent.com/81764858/142821761-7fea211c-e6fe-4ce9-8f9e-8d01dc611ce8.png)

![Course Edit Feature](https://user-images.githubusercontent.com/81764858/142821860-62e968e6-a09a-41e1-9405-8a6490b4e4af.png)

#### Errors
Description | Result
--|--
Writing the wrong id in the URL address | redirect to Not Found component
The course name field | 
The course name field is empty | This field is required
The course name field contains one letter | Too short
The course name field contains more than fifty letters | Too long

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)