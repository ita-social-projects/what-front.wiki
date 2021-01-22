### Mentors Table Component

#### Process
- Admin, Secretaries, Mentors are able to use this component
- This component shows a table of active or disabled mentors registered in the system 
- After clicking on the sidebar's tab **_Mentors_** system will redirect Admin, Secretary or Mentor to the List of Mentors feature
- The system sends a request to the server and if it is successfully loaded, will show Mentors table, which consist of 10 mentors per page
- Using this component, Both Admin and Secretary are able to reach the **_Edit mentor details_** component
- Using this component Admin, Secretaries and Mentors are able to reach the **_Mentor`s details_** component
- Admin and Secretary have access to the **_Add a Mentor_** component
- If the system has more than 10 mentors, the user can see pagination in the right corner with total quantity of mentors
- Admin, Secretaries and mentors can sort this list by clicking on every name of table head or on arrow icon.

#### Requirements
- User must be logged in as Admin, Secretary, or Mentor
   - The search field is empty by default, only a placeholder value is set. There is an available search by First and Last Mentor's name
   - By clicking on every row of table user will be redirected to the **_Mentor's details_** component
- User must be logged in as Admin or Secretary
   - __Add a Mentor__ button redirects to the **_Add a Role_** component
   - __Edit__ icon on every row redirects to the **_Mentor's editing_** component
   - By clicking on the switch input- Table of disabled(switch value true)/active(switch value false) mentors will be shown
- A loader will be shown before each render of mentors
- If user is on the second page (or more, but not on the first) and click on the switch input or starts to search mentors, user will get corresponding mentors, and current page will become first one
- During loading of mentors - the user does not see pagination and total quantity of mentors
- Default sorting is by number `#` ![image](https://user-images.githubusercontent.com/72501713/105399337-27bdd200-5c2c-11eb-88c8-09013c723312.png)
- By sorting a specific column the corresponding arrow must be rotate 180°
- Arrow direction downwards(`#` - Ascending; Name, Surname, Email - alphabetically(sorting utf-8 strings))
- Arrow direction upwards - depends on which column you are clicking (sorting of corresponding column - is the opposite of what is written above)

Active mentors:
![image](https://user-images.githubusercontent.com/72501713/105359044-9fc1d300-5bff-11eb-9c32-1dce2d004d0e.png)

Disabled mentors:
![image](https://user-images.githubusercontent.com/72501713/105359126-c2ec8280-5bff-11eb-8c76-511ec0e7b490.png)

2 page:
![image](https://user-images.githubusercontent.com/72501713/105359290-f4654e00-5bff-11eb-87a4-855dff451adf.png)

Searching:
![image](https://user-images.githubusercontent.com/72501713/105359228-df88ba80-5bff-11eb-88fb-075d8fe67274.png)

Sorting:

https://user-images.githubusercontent.com/72501713/105359589-4a39f600-5c00-11eb-941b-bdf89e1a9678.mp4

#### Errors
Description | Result
--|--
The search field is filled with a name that doesn't exist | Mentor is not found

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)