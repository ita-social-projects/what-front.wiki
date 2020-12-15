### Course details

#### Process
- Admin and Secretary have access to this component from List of Students
- This feature allows us to edit details of a specific student, which we get by student ID
- After clicking on __icon__ edit details - system will redirect user to __Student Tabs__ component with active Tab(_tab color: yellow_) __Edit student details__ and relevant content
- The system sends a request to the server and if the request is successufully loaded, it will show us Student Tabs
- __Not Found__ component will be rendered if student with such ID doesn't exist

#### Requirements
- User must be logged in as a Secretary or Admin
- Until the students are downloaded, inside "Edit student details" component the loader is being shown
- Until the groups are downloaded, under the input for adding groups - the loader is being shown
- The Button __arrow__, to the left of the first tab, is enabled and redirects us to the previous component(List of Students)
- After clicking on the button "__Save__" or "__Exclude__", we send a request, and during this time, the buttons "__Save__" and "__Exclude__" are disable -> if request is successful - the system will redirect user to the __List of Students__ -> if request is not successful -> the user keep staying in this component and the buttons become enable
- By clicking on the button "__Clear__" we return all inputs values to their initial state 
- By clicking on the button "__Exclude__" we will remove current student and system will redirect us to the updated List Of Students
- Clicking on the __Student details__ Tab - this tab becomes an active and shows us relevant content

![Edit student details loading](https://user-images.githubusercontent.com/72501713/102127055-0dd6e580-3e5d-11eb-82c1-1bc470d1c733.png)

![Edit student details loaded](https://user-images.githubusercontent.com/72501713/102127037-07e10480-3e5d-11eb-8524-54cf1a4daa67.png)

#### Errors
Description | Result
--|--
description | error

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)