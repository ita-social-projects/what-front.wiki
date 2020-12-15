### Edit Secretary's details

#### Process
- Admin have access to this component from __List of Secretaries__
- This feature allows to edit information details about Secretary by their ID
- After clicking on the __Edit__ button system will redirect the user to the __Secretaries Tabs__ component with an active Tab of Edit Secretary and relevant content
- After clicking on the buttons the system sends a request to the server and if the request is successfully loaded will render the Edit Secretary form
- __Not Found__ component will be rendered if secretary with current ID doesn't exist

#### Requirements
- User must be logged in as Admin
- While the system processes a request, the user can see the loader
- When the user presses the Secretary's details tab the system shows features content and the tab becomes an active
- When the user is on the Secretary's details tab and pressing the refresh button the system make an active tab of Edit Secretary
- The first name field contains the secretary's name with the current ID. Latin letters are available
- The last name field contains the secretary's last name with the current ID. Latin letters are available
- The email address field contains the secretary's email with the current ID. Input only allowed in the mail address format
- The Fire button is activated if the form is loaded, valid and no changes have been made to the form. When the user makes changes in any field the Fire button is disabled
- The Clear button is disabled if the form is loaded and no changes have been made to the form. When the user makes changes in any field the Clear button is active
- The Save button is disabled if no changes have been made to the form. When the user makes changes in any field and the form is valid the Save button is active

![Edit Secretary's details](https://user-images.githubusercontent.com/50587976/102215078-e2e2a500-3ee1-11eb-9b1f-7bc78c4cb56d.png)
![Edit Secretary's details validation](https://user-images.githubusercontent.com/50587976/102215133-f726a200-3ee1-11eb-8982-45ed046d6170.png)
![Edit Secretary's details loading](https://user-images.githubusercontent.com/50587976/102215219-14f40700-3ee2-11eb-826a-a0ab1081d252.png)

#### Errors
Description | Result
--|--
Writing the wrong id in the URL address | redirect to Not Found component
The First name field is empty | This field is required
The Last name field is empty | This field is required
The Email address field is empty | This field is required
The First name field contains one letter | Too Short!
The Last name field contains one letter | Too Short!
The First name field contains more than fifty letters | Too Long!
The Last name field contains more than fifty letters | Too Long!
Writing numbers in the First name field | Invalid name
Writing numbers in the Last name field | Invalid last name
Writing non-email format in the Email address field | Invalid email

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)