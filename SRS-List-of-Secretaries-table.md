### List of Secretaries table component

#### Process
- Admin and Secretary can use this component
- This component shows a table of all secretaries registered in the system 
- After the authorization system redirect the user to the system
- After clicking on Secretary in the sidebar menu the system will redirect the user to the List of Secretary
- The system sends a request to the server and if the request is successfully loaded, it shows a table of active Secretaries
- From this component, Admin and Secretary can reach the secretary's details component
- From this component, Admin can reach the Edit secretary component and add a secretary component
- Add a secretary button that redirects Admin to the unassigned list
- If the system has more than ten active secretaries, the user can see pagination above the table on the right side of the screen
- Admin, Secretary can use switcher, which shows disabled Secretaries
- Admin, Secretary can sort the table by clicking on table hade with arrow icon

#### Requirements
- User logged in as Admin or Secretary
   - Search field is empty by default. Letters are allowed. There is an available search by name and Surname
   - Clicking on the table row will redirect the user to the Secretary's details component
   - Above the table on the left side the user can see two icons. Both icons are disabled. In the future, the user can choose a style of rendering information about Secretaries (table or cards)
   - Above the table, after the Search field, the user can see switcher, which switch render from active Secretaries to disabled Secretaries and back
   - The user can see the loader during the download of the secretaries
   - If the user is on the second page (or more, but not on the first) and click on the switch input or starts to search mentors, the user will get corresponding secretaries, and the current page will become the first one
   - During loading of secretaries - the user does not see pagination and the total quantity of secretaries
   - Default sorting is by number `#`
   - By sorting a specific column the corresponding arrow must be rotated 180°
   - Arrow direction downwards (# - Ascending; Name, Surname, Email - alphabetically(sorting utf-8 strings))
   - Arrow direction upwards - depends on which column you are clicking (sorting of the corresponding column - is the opposite of what is written above)
- User logged in as Admin
   - Add a secretary button is enabled and clicking on it will redirect Admin to the Add Role component
   - Edit icon in the table on each row is enabled and clicking on it will redirect Admin to the Edit Secretary component

#### Screens
- Active Secretaries
- ![Active Secretaries](https://user-images.githubusercontent.com/82518924/122243770-0c9a7a00-cecd-11eb-86d7-707e2f3d792a.png)
- Disabled Secretaries
- ![Disabled Secretaries](https://user-images.githubusercontent.com/82518924/122243893-220fa400-cecd-11eb-9b6a-2015f15f40a9.png)
- Loader
![Loader](https://user-images.githubusercontent.com/50587976/105524928-ffe07400-5ce8-11eb-8d35-5eb49305fba6.png)
- Style icons
![Style icons](https://user-images.githubusercontent.com/50587976/105525149-5baafd00-5ce9-11eb-886c-db8eb42fd06e.png) 
- Search field
![Search field](https://user-images.githubusercontent.com/50587976/105525276-89904180-5ce9-11eb-9cae-a2232024156f.png)
- Switcher
![Switcher](https://user-images.githubusercontent.com/50587976/105525371-ad538780-5ce9-11eb-8e7d-57fca6026058.png)
- Add Secretary button
![Add Secretary](https://user-images.githubusercontent.com/50587976/105525566-f1468c80-5ce9-11eb-8ad0-4c81a697e526.png)
- Sort arrow
![Sort arrow](https://user-images.githubusercontent.com/50587976/105525868-51d5c980-5cea-11eb-8dd8-f976c9e8cadb.png)
- Edit icon
![Edit icon](https://user-images.githubusercontent.com/50587976/105525787-32d73780-5cea-11eb-996c-23c95094d59e.png)

#### Errors
Description | Result
--|--
The search field is filled with a name that doesn't exist | Secretary is not found

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)