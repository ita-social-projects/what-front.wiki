Process
* This feature shows a list of all unassigned users in the system
* The system sends a request to the server and if the request is successfully loaded, it shows list of all unassigned users
* Depends on role in cookie current user could add role to users from list:
 > *  Admin  could add all roles to user
>  *  Secretery  could add only "mentor" and "student" roles
> * Mentor could add only "student" role
* When role was added, user will be deleted from list of unassigned

Requirements
* User must be logged in as Admin, Secretery or Mentor
* Serch field is empty by default. Letters are allowed
* Add a role button is enabled
* Select item on every card is enabled
