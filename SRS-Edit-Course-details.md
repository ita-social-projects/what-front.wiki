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
- After clicking on the button "__Save__", we send a request, and during this time, this button is disabled. If a request is successful - the system will redirect the user to the __List of Courses__. If request is failed the user keeps staying in this component and the button becomes enabled
- By clicking on the button "__Clear__" we return all inputs values to their initial state 
- Clicking on the __Сourse details__ Tab - this tab becomes active and shows us relevant content
- If the user is on the __Course details__ Tab and clicks the refresh button the system will make an active Tab of __Edit course details__
- The course name field contains the course name with the current ID
- **Course name** field allows to change and update the course's name 
   **** This field requires to put in whether Latin letters, in upper or lower case, spaces between words numbers or all of them
- The Clear button is disabled if the form is loaded and no changes have been made to the form. When the user makes changes in any field the Clear button is active
- The Save button is disabled if no changes have been made to the form. When the user makes changes in any field and the form is valid the Save button is active

![Edit Course Loading](https://user-images.githubusercontent.com/72501713/102137378-cb68d500-3e6b-11eb-95a2-92911348db27.png)

![Course Edit Feature](https://user-images.githubusercontent.com/72501713/102137521-0408ae80-3e6c-11eb-9181-8310705e98ab.png)

#### Errors
Description | Result
--|--
Writing the wrong id in the URL address | redirect to Not Found component
The course name field | 
The course name field is empty | This field is required
The course name field contains one letter | Too short
The course name field contains more than fifty letters | Too long

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)