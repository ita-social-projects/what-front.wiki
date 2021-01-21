### Mentors Table Component

#### Process
- Admin, Secretaries, Mentors are able to use this feature
- This feature shows a list of all active mentors registered in the system 
- After clicking on the header's tab **_Mentors_** system will redirect Admin or/and Secretary to the List of Mentors feature
- The system sends a request to the server and if it is successfully loaded, will show List of Mentors, which consist of cards with particular details
- Using this component, Both Admin and Secretary are able to reach the **_Edit mentor details_** component
- Using this component Admin, Secretaries and Mentors are able to reach the **_Mentor`s details_** component
- Admin and Secretary have access to the **_Add a Mentor_** component
- If the system has more than nine mentors, the user can see pagination at the bottom of the screen

#### Requirements
- User logged in as Admin, Secretary, or Mentor
   - The search field is empty by default, only a placeholder value is set. There is an available search by First and Last Mentor's name
   - __Details__ button in every card redirects to the **_Mentor's details_** feature
- User logged in as Admin or Secretary
   - __Add a Mentor__ button redirects to the **_Add a Role_** feature
   - __Edit__ icon in every card redirects to the **_Mentor's editing_** feature

![List of Mentors](https://user-images.githubusercontent.com/56606870/101776403-8a826080-3af9-11eb-9da2-fbb2e778a27f.png)

#### Errors
Description | Result
--|--
The search field is filled with a name that doesn't exist | Mentor is not found

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)