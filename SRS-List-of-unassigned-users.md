[WIP]

### List of unassigned users

#### Process
* This feature shows a list of all unassigned users in the system
* The system sends a request to the server and if the request is successfully loaded, it shows a list of all unassigned users
* Depends on a role in cookie current user can add a role to users from the list:
   * Admin can add any role to the user
   * Secretary can add only "mentor" and "student" roles
* When the role was added, the user will be deleted from the list of unassigned

[EDIT]

* [When the role was added, the user will be deleted from the list of unassigned users]

#### Requirements
* Admin and secretaries have access to this component
* User must be logged in as Admin or Secretary
* Serch field is empty by default. Letters are allowed

[EDIT]

* ['Search field' is empty by default. Letters are allowed]

* Add a role button is enabled

[EDIT]

* ['Add a role' button is enabled]
* Select item on every card is enabled

[EDIT]

* ['Select' item on every card is enabled]

![List of unassigned users](https://user-images.githubusercontent.com/34777494/145626935-35a144aa-813e-42ec-befa-8d81f6ce19b9.png)
![Search error](https://user-images.githubusercontent.com/34777494/145627257-6f7cd5f2-a54b-41f7-9576-ae4299cd13a8.png)


Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)