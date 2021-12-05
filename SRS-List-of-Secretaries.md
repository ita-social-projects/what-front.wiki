[WIP]
### List of Secretaries feature

#### Process
- Admin and Secretary can use this component
- This feature shows a list of all secretaries registered in the system 
- After the authorization system redirect the user to the List of Secretaries feature

##### [EDIT]
 [_After authorization the system redirects the User to the main page and after clicking on 'Secretary' icon in the sidebar menu the User will be redirected to 'List of Secretaries' page_]

- The system sends a request to the server and if the request is successfully loaded, it shows cards of all Secretaries

##### [EDIT]
 [_In the previous chapter must be specified which displaying is default one. If table is default one, so the User must click 'cards' icon to change the displaying of list_]

- From this component, Admin and Secretary can reach the 'Secretary's details' component
- From this component, Admin can reach the 'Edit' secretary component and 'Add a secretary' component
- ___'Add a secretary'___ button redirects Admin to the unassigned list
- If the system has more than nine secretaries, the user can see pagination at the bottom of the screen

#### Requirements
- User logged in as Admin or Secretary
   - __'Search'__ field is empty by default. Letters are allowed
   - __'Details'__ button is enabled

##### [CREATE]
  [_'Details' button is absent on mockup, download the newest mockup or delete info about button_]

- User logged in as Admin
   - __'Add a secretary'__ button is enabled
   - __'Edit'__ icon on every card is enabled

![List of Secretaries](https://user-images.githubusercontent.com/50587976/99951224-664b2380-2d86-11eb-87d3-dbe844c9156b.png)

#### Errors
Description | Result
--|--
The search field is filled with a name that doesn't exist | Secretary is not found

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)