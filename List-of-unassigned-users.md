Process
* This feature shows a list of all unassigned users in the system
* The system sends a request to the server and if the request is successfully loaded, it shows list of all unassigned users
* Depends on role in cookie current user could add role to users from list:
 > *  Admin  could add all roles to user
>  *  Secretery  could add only "mentor" and "student" roles
* When role was added, user will be deleted from list of unassigned

Requirements
* Admin and secretaries have access to this component
* User must be logged in as Admin, Secretery or Mentor
* Serch field is empty by default. Letters are allowed
* Add a role button is enabled
* Select item on every card is enabled
![photo_2020-12-16_17-33-37](https://user-images.githubusercontent.com/31963187/102370327-fe2ade80-3fcd-11eb-89f8-a9659d310f2d.jpg)
![photo_2020-12-16_17-34-52](https://user-images.githubusercontent.com/31963187/102370324-fd924800-3fcd-11eb-92f3-e1e7c4599fd8.jpg)
![photo_2020-12-16_17-33-37 (2)](https://user-images.githubusercontent.com/31963187/102370329-fe2ade80-3fcd-11eb-9687-debdae6d156f.jpg)
![photo_2020-12-16_17-33-39](https://user-images.githubusercontent.com/31963187/102370330-fec37500-3fcd-11eb-965f-283c517d01a0.jpg)
#### Errors
Description | Result
--|--
Writing the wrong id in the URL address | redirect to Not Found component

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)