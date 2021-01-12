### Secretary's details

#### Process
- Admin and Secretaries have access to this component from __List of Secretaries__
- This feature shows information details about Secretary by their ID
- If the user logged in as Admin than after clicking on __Card__ or __Details__ button system will redirect the user to the __Secretaries Tabs__ component with an active Tab of Secretary's details and relevant content
- If the user logged in as Secretary than after clicking on __Card__ or __Details__ button system will redirect the user to the Secretary's details feature
- After clicking on the Card or Details button the system sends a request to the server and if the request is successfully loaded will render Secretary's details information
- __Not Found__ component will be rendered if secretary with current ID doesn't exist

#### Requirements
- User logged in as Admin or Secretary
   - While the system processes a request, the user can see the loader
- User logged in as Admin   
   - __Arrow Button__ is enabled. Pressing the button the system will redirect the user to the __List of Secretaries__
   - When Admin presses the Edit Secretary tab the system shows features content and the tab becomes an active
   - When Admin is on the Edit secretary's tab and pressing the refresh button the system make an active tab of Secretary's details

![Secretary's details](https://user-images.githubusercontent.com/50587976/101831171-41083480-3b3e-11eb-95b8-4107be52a63f.png)
![Secretary's details loading](https://user-images.githubusercontent.com/50587976/101831289-6301b700-3b3e-11eb-8f43-eff09f740eb6.png)

#### Errors
Description | Result
--|--
Writing the wrong ID in the URL address | redirect to Not Found component

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)