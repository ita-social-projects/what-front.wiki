### List of Mentors feature

#### Process
- Admin, Secretaries and Mentors are able to use this feature
- This feature shows a list of all active mentors registered in the system 
- After clicking on header's tab **`Mentors`** system will redirect Admin or/and Secretary to List of Mentors feature
- The system sends a request to the server and if it is successufully loaded, will show List of Mentors, which consist of cards with particular details
- Using this component, Both Admin and Secretary are able to reach the **_Edit mentor details_** component
- Using this component Admin, Secretaries and Mentors are able to reach t the **_Mentor`s details_** component
- Admin and secretary have access to the **_Add a Mentor_** component

#### Requirements
- User must be logged in as Admin, Secretary or Mentor
- Search field is empty by default, only placeholder value is setted. There is available search by First Mentor's Name, which works on `onChange` event
- __Add a Mentor__ button redidects to the **_`Add a Role`_**
- __Edit__ icon in every card redirects to the **_Mentors's editing_** feature
- __Details__ button in every card redirects to the **_Mentors's details_** feature


![List of Mentors](https://user-images.githubusercontent.com/56606870/101776403-8a826080-3af9-11eb-9da2-fbb2e778a27f.png)

#### Errors
Description | Result
--|--
description | error

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)