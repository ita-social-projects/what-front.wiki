### Edit mentor details


#### Process
- Admin and Secretary have access to this component from _**List of Mentors**_
- This feature allows to edit details of a particular mentor, which can be approached by mentor ID
- After clicking on icon _**Edit**_ - system will redirect user to __Mentors Tabs__ component with an active Tab(_tab color: yellow_) __Edit mentor details__ and relevant content
- The system sends a request to the server and if the request is successufully loaded, it will show  __Mentors Tabs__ 
- __Not Found__ component will be rendered if course with current ID doesn't exist

#### Requirements for the Form
- User is able to edit all fields in the _**Edit course details**_ component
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
 

#### General Requirements 
- User must be logged in as Secretary or Admin
- Until the mentor are downloaded, inside _**Edit course details**_ component the loader is being shown
- The Button __Arrow__, which is shown as an icon and located next to the left of the first tab, is enabled and redirects us to the previous component(_**List of Mentors**_)
- Clicking on the __Mentor details__ Tab - this tab becomes an active and shows us relevant content

#### Errors
Description | Result
--|--
description | error

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)