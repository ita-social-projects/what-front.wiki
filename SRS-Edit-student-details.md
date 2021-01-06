### Edit student details

#### Process
- Admin, Secretaries and Mentors have access to this component from List of Students
- This feature allows us to edit details of a specific student, which we get by student ID
- After clicking on __icon__ edit details - system will redirect user to __Student Tabs__ component with active Tab(_tab color: yellow_) __Edit student details__ and relevant content
- The system sends a request to the server and if the request is successufully loaded, it will show us Student Tabs
- __Not Found__ component will be rendered if student with such ID doesn't exist

#### Requirements for the Form
- User is able to edit all fields in the _**Edit student details**_ component
- There are **4** fields in the form with accordant validation in every of it:

 1. _**First name**_ field allows to change and update the student's first name 
   **** This field requires to put in whether Latin letters, in upper or lower case

 2. _**Last name**_ field allows to change and update the student's last name 
   **** This field requires to put in whether Latin letters, in upper or lower case

 3. _**Email**_ field allows to change and update the student's email 
   **** This field requires to put in whether Latin letters, in upper or lower case, numbers or all of them 
   **** This field requires to put in `**@**` symbol in the end after typed expression
   **** This field requires to add an _post address_ in the end after `**@**` symbol
   (_For example: "fsasdwqrew87@gmail.com"_)

 4. _**Groups**_ field allows us to add group to the student's groups by filling in an accordant input or selecting from the list of existing groups 
   **** This field requires to put in whether Latin letters, in upper or lower case, spaces between words, numbers or all of them
   **** This field allows to remove and update the student's groups name by clicking on a **"X"** button, which is located opposite to the group's name in every, defined some time ago, group's name

#### General Requirements
- User must be logged in as an Admin, Secretary or Mentor
- Until the student by id is downloaded, inside "Edit student details" component the loader is being shown
- Until the all groups are downloaded, inside "Edit student details" component the loader is being shown
- Until the groups by student id are downloaded, under the input for adding groups - the loader is being shown
- The Button __arrow__, to the left of the first tab, is enabled and redirects us to the previous component(List of Students)
- After clicking on the button "__Save__" or "__Exclude__", we send a request, and during this time, the buttons "__Save__" and "__Exclude__" are disable -> if request is successful - the system will redirect user to the __List of Students__ -> if request is not successful -> the user keeps staying in this component and the buttons become enable
- By clicking on the button "__Clear__" we return all inputs values to their initial state 
- By clicking on the button "__Exclude__" we will remove current student and system will redirect us to the updated List Of Students
- Clicking on the __Student details__ Tab - this tab becomes an active and shows us relevant content

![Edit student details loading](https://user-images.githubusercontent.com/72501713/102127055-0dd6e580-3e5d-11eb-82c1-1bc470d1c733.png)

![Edit student details loaded](https://user-images.githubusercontent.com/72501713/102127037-07e10480-3e5d-11eb-8524-54cf1a4daa67.png)

#### Errors
Description | Result
--|--
If the user fills in any field for the first time and this value is not valid | Error will be shown only after onBlur event
If the user fills in this field not the first time | error will be shown every time when value is not valid
Writing the wrong id in the URL address | redirect to Not Found component
First name field is empty | This field is required
Last name field is empty | This field is required
Email address field is empty | This field is required
First name field contains one letter | Too Short!
Last name field contains one letter | Too Short!
First name field contains more than fifty letters | Too Long!
Last name field contains more than fifty letters | Too Long!
First name field contains at least one symbol or number | Invalid first name
Last name field contains at least one symbol or number | Invalid Last name
Writing non-email format in the Email address field | Invalid email
description | error

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)