### List of Secretaries table component

#### Process
- Admin and Secretary can use this component
- This component shows a table of all secretaries registered in the system 
- After the authorization system redirect the user to the system
- After clicking on Secretary in the sidebar menu the system will redirect the user to the List of Secretary
- The system sends a request to the server and if the request is successfully loaded, it shows a table of active Secretaries
- From this component, Admin and Secretary can reach the secretary's details component
- From this component, Admin can reach the Edit secretary component and add a secretary component
- ___Add a secretary___ button redirects Admin to the unassigned list
- If the system has more than ten active secretaries, the user can see pagination above the table on the right side of the screen
- Admin, Secretary can use switcher, which shows disabled Secretaries
- Admin, Secretary can sort the table by clicking on table hade with arrow icon

#### Requirements
- User logged in as Admin or Secretary
   - Search field is empty by default. Letters are allowed. There is an available search by name and Surname


   - __Details__ button is enabled
- User logged in as Admin
   - __Add a secretary__ button is enabled
   - __Edit__ icon on every card is enabled

#### Errors
Description | Result
--|--
The search field is filled with a name that doesn't exist | Secretary is not found

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)