### Edit mentor details


#### Process
- Admin and Secretary have access to this component from _**List of Mentors**_
- This feature allows to edit details of a particular mentor, which can be approached by mentor ID
- After clicking on icon _**Edit**_ - system will redirect user to __Mentors Tabs__ component with an active Tab(_tab color: yellow_) __Edit mentor details__ and relevant content
- The system sends a request to the server and if the request is successufully loaded, it will show  __Mentors Tabs__ 
- __Not Found__ component will be rendered if mentor with current ID doesn't exist

#### Requirements for the Form
- User is able to edit all fields in the _**Edit mentor details**_ component
- There are **5** fields in the form with accordant validation in every of it:

 1. _**First name**_ field allows to change and update the mentor's first name 
   **** This field require to put in whether Cyrillic, Latin letters, in upper or lower case, numbers or all of them

 2. _**Last name**_ field allows to change and update the mentor's last name 
   **** This field require to put in whether Cyrillic, Latin letters, in upper or lower case, numbers or all of them

 3. _**Email**_ field allows to change and update the mentor's first name 
   **** This field require to put in whether Cyrillic, Latin letters, in upper or lower case, numbers or all of them 
   **** This field require to put in `**@**` symbol in the end after typed expression
   **** This field require to add an _post address_ in the end after `**@**` symbol
   (_For example: "admUлодрваеne87@gmail.com"_)

 4. _**Groups**_ field allows to change/add update the mentor's groups name by filling in an accordant input
   **** This field require to put in whether Cyrillic, Latin letters, in upper or lower case, numbers or all of them
   **** This field field allows to remove and update the mentor's groups name by clicking on a **"X"** button, which is located opposite to the group's name in every, defined some time ago, group's name

 5. _**Courses**_ field allows to change/add/remove and update the mentor's courses name 
  *** This field require to put in whether Cyrillic, Latin letters, in upper or lower case, numbers or all of them
  **** This field field allows to remove and update the mentor's course name by clicking on a **"X"** button, which is located opposite to the group's 
 name in every, defined some time ago, group's name

![image](https://user-images.githubusercontent.com/72501713/103755185-778e7d80-501e-11eb-9e87-e33dd1e21ccf.png)
 

#### General Requirements 
- User must be logged in as Secretary or Admin
- Until the mento by id is downloaded, inside _**Edit mentor details**_ component the loader is being shown
- Until the all groups are downloaded, inside "Edit mentor details" component the loader is being shown
- Until the groups by student id are downloaded, under the input for adding groups - the loader is being shown
- Until the all courses are downloaded, inside "Edit mentor details" component the loader is being shown
- Until the courses by student id are downloaded, under the input for adding courses - the loader is being shown
- The Button __Arrow__, which is shown as an icon and located next to the left of the first tab, is enabled and redirects us to the previous component(_**List of Mentors**_)
- After clicking on the button "__Save__" or "__Exclude__", a request is send, and during this time, the buttons "__Save__" and "__Exclude__" are disable d-> if a request is successful - the system redirects user to the **List of Mentors** -> if a request is not successful -> the user keeps staying in this component and the buttons become enable
- By clicking on the button "__Clear__" all inputs values return to their initial state 
- By clicking on the button "__Fire__" current mentor is being removed and system redirects user to the updated **List of Mentors**
- Clicking on the **Mentor details** Tab - this tab becomes an active and shows a relevant content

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