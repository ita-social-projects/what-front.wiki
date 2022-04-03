### Mentors Table Component

#### Process
- Admin, Secretaries, Mentors are able to use this component
- This component shows a table of active or disabled mentors registered in the system 
- After clicking on the sidebar's tab **_Mentors_** system will redirect Admin, Secretary or Mentor to the List of Mentors feature
- The system sends a request to the server and if it is successfully loaded, will show Mentors table, which consist of 9 mentors per page
- Using this component, Both Admin and Secretary are able to reach the **_Edit mentor details_** component
- Using this component Admin, Secretaries and Mentors are able to reach the **_Mentor`s details_** component
- Admin and Secretary have access to the **_Add a Mentor_** component
- The user can see pagination in the right corner with the total number of mentors and the number of displayed mentors in the table
- Admin, Secretaries and mentors can sort this list by clicking on every name of table head or on arrow icon.

#### Requirements
- User must be logged in as Admin, Secretary, or Mentor
   - The search field is empty by default, only a placeholder value is set. There is an available search by full First and Last Mentor's name, as well as by part of the First and Last Mentor's name
   - By clicking on every row of table user will be redirected to the **_Mentor's details_** component
- User must be logged in as Admin or Secretary
   - __Add a Mentor__ button redirects to the **_Add a Role_** component
   - __Edit__ icon on every row redirects to the **_Mentor's editing_** component
   - By clicking on the switch input- Table of disabled(switch value true)/active(switch value false) mentors will be shown
- A loader will be shown before each render of mentors
- If user is on the second page (or more, but not on the first) and click on the switch input or starts to search mentors, user will get corresponding mentors, and current page will become first one
- During loading of mentors - the user does not see pagination and total quantity of mentors
- By sorting a specific column the corresponding arrow must be rotate 180°
- Arrow direction downwards( Name, Surname, Email - alphabetically(sorting utf-8 strings ))
- Arrow direction upwards - depends on which column you are clicking (sorting of corresponding column - is the opposite of what is written above)

Active mentors:
![image](https://user-images.githubusercontent.com/82518924/122244552-a5c99080-cecd-11eb-8cdb-51d225a0fba2.png)

Disabled mentors:
![image](https://user-images.githubusercontent.com/82518924/122244815-d9a4b600-cecd-11eb-9870-5cde27b32f8f.png)

2 page:

![image](https://user-images.githubusercontent.com/82518924/122244866-e88b6880-cecd-11eb-90d5-7b782342a98f.png)

Searching:

![image](https://user-images.githubusercontent.com/82518924/122245084-14a6e980-cece-11eb-91d6-c83f86f8aa11.png)

Sorting:

https://user-images.githubusercontent.com/82518924/122245380-59328500-cece-11eb-9a8c-07a57dc02e59.mp4

#### Errors
Description | Result
--|--
The search field is filled with a name that doesn't exist | Mentor is not found

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)