### List of Secretaries feature

#### Process
- Admin and secretaries can use this component
- This feature shows a list of all secretaries registered in the system 
- After the authorization system redirect the user to the List of Secretaries feature
- The system sends a request to the server and if the request is successfully loaded, it shows cards of all Secretaries
- From this component, Admin and Secretaries can reach the secretary's details component
- From this component, Admin can reach the Edit secretary component and add a secretary component
- ___add a secretary___ button redirects Admin to the unassigned list
- If the system has more than nine secretaries, the user can see pagination at the bottom of the screen.

#### Requirements
- User must be logged in as Admin or Secretary
- Search field is empty by default. Letters are allowed
- __Add a secretary__ button is enabled only if the user logged in as Admin
- __Edit__ icon on every card is enabled only if the user logged in as Admin

![List of Secretaries](https://user-images.githubusercontent.com/50587976/99951224-664b2380-2d86-11eb-87d3-dbe844c9156b.png)

#### Errors
Description | Result
--|--
The search field is filled with a name that doesn't exist | Secretary is not found

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)