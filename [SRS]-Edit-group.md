### Edit mentor details


#### Process
- Admin, Secretary have access to this component from _**List of Groups**_
- This feature allows editing details of a particular group
- After clicking on icon _**Edit**_ - system will redirect user to __Group Tabs__ component with an active Tab(_tab color: yellow_) __Edit Group__ and relevant content
- The system sends a request to the server and if all requests are successfully fulfilled, the form will be rendered with current field values
- While requests are pending, __Loader__ is rendered
- __Not Found__ component will be rendered if group with current ID doesn't exist

#### Requirements for the Form
- User is able to edit all fields in the form
- There are **6** fields in the form with accordant validation in every of it:

 1. _**Group name**_ field allows changing group name 
   **** Cyrillic letters, Latin letters, upper, lower case, numbers, underscore, hyphen are allowed

 2. _**Course**_ select list allows choosing group course from the list of all courses

 3. _**Start date**_ field allows changing group starting date 
   **** Valid date in format DD.MM.YYYY is required

 4._**Finish date**_ field allows changing group finishing date 
   **** Valid date in format DD.MM.YYYY is required
   **** Date Value should be bigger then Start date value

 5. _**Mentors**_ field allows changing list of group's mentors
   **** This field requires string in format "firstName lastName" of the existing mentor
   **** User can choose name from list of tips
   **** Click on Button "+" provokes adding mentor to the list of group mentors
   **** Click on the symbol "X" near mentor's name provokes removing mentor from the list of group mentors

  5. _**Students**_ field allows changing list of group's students
   **** This field requires string in format "firstName lastName" of the existing student
   **** User can choose name from list of tips
   **** Click on Button "+" provokes adding student to the list of group students
   **** Click on the symbol "X" near student's name provokes removing student from the list of group students
 
![Group editing](https://user-images.githubusercontent.com/47292994/102237472-6067de80-3efd-11eb-8ed0-58ce1d519c82.png)

![Group editing](https://user-images.githubusercontent.com/47292994/102237590-7bd2e980-3efd-11eb-89f7-fcd2d6661623.png)

![Group editing](https://user-images.githubusercontent.com/47292994/102237626-87beab80-3efd-11eb-95b5-def78e6075e4.png)

#### General Requirements 
- User must be logged in as Secretary or Admin
- The Button __Arrow__, which is shown as an icon and located next to the left of the first tab, is enabled and redirects us to the previous component(_**List of Groups**_)
- Clicking on the __Mentor Groups__ Tab - this tab becomes an active and shows us relevant content

#### Errors
Description | Result
--|--
description | error