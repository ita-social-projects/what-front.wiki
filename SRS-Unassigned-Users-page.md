[WIP]
### ~List of unassigned users~ ['Unassigned Users' page]
#### Process

* **[ADD]** The feature is only available to users authenticated as 'Admin' or ' Secretary'
* The feature shows the list of all unassigned users in the system
* The system sends a request to the server and if the request is successfully loaded, it shows the list of all unassigned users
* **[EDIT]** ~Depends on a role in cookie current user can add a role to users from the list:~ Depending upon a role specified in cookie, the authorized user can add a role to listed users:
   * **[EDIT]** ~Admin can add any role to a user~ 'Admin' can add 'Mentor'/'Student'/'Secretary' roles
   * **[EDIT]** ~Secretary can add only "mentor" and "student" roles~ 'Secretary' can add only 'Mentor' or 'Student' roles
* **[EDIT]** ~When the role was added, the user will be deleted from the list of unassigned~ Once the role has been assigned to a user, the user is deleted from the list of unassigned users


#### Requirements
* **[EDIT]** ~Admin and secretaries have access to this component~ 'Admin' and 'Secretary' users have access to this feature
* **[EDIT]** ~User must be logged in as Admin or Secretary~ User must be authorized as 'Admin' or 'Secretary'
* **[EDIT]** ~Serch field is empty by default. Letters are allowed~ Search field is empty by default.
* **[ADD]** Non-literal input in the search field leads to 'No one has been found' message displayed 
* **[ADD]** 'No one has been found' message is displayed if no unassigned users left in the system
* **[EDIT]** ~Add a role button is enabled~ ~['Add a role' button is enabled]~ 'Add role' button is enabled in the row with the unassigned user
* **[EDIT]** ~Select item on every card is enabled~ ~['Select' item on every card is enabled]~ 'Choose role' dropdown is enabled for every item in the 'Unassigned Users' list
* **[ADD]** Values in the 'Name', 'Surname' and 'Email' columns are horizontally aligned with 'Choose role' dropdown and 'Add role' button as long as the user is listed in the 'Unassigned Users' list

![List of unassigned users](https://user-images.githubusercontent.com/34777494/145626935-35a144aa-813e-42ec-befa-8d81f6ce19b9.png)
![Search error](https://user-images.githubusercontent.com/34777494/145627257-6f7cd5f2-a54b-41f7-9576-ae4299cd13a8.png)


Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)