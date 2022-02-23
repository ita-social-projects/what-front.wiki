[WIP]
### List of Secretaries table component

#### Process
- Admin and Secretary can use this component
- This component shows a table of all secretaries registered in the system 
- After the authorization system redirect the user to the system
##### [EDIT]
  [_After authorization the system redirects the user to the main page Admin homepage STUDENTS, secretary homepage MENTORS_]

- After clicking on Secretary in the sidebar menu the system will redirect the user to the List of Secretary
##### [EDIT]
  [_After clicking on 'Secretary' icon in the sidebar menu the system redirects the user to the 'List of Secretaries'page_]
 
- The system sends a request to the server and if the request is successfully loaded, it shows a table of active Secretaries
- From this component, Admin and Secretary can reach the secretary's details component
- From this component, Admin can reach the Edit secretary component and Add a secretary component
- 'Add a secretary' button redirects Admin to the unassigned list
- If the system has more than ten active secretaries, the user can see pagination above the table on the right side of the screen
- Admin, Secretary can use switcher, which shows disabled Secretaries
- Admin, Secretary can sort the table by clicking on table head with arrow icon

#### Requirements
- User logged in as Admin or Secretary
   - Search field is empty by default. Letters are allowed. There is an available search by name and Surname
##### [ADD]
   [_Must be specified whether Cyrillic letters, Latin letters, lowercase and uppercase letters, apostrophe, hyphen for double names, min./max characters can be used_]

   - Clicking on the table row will redirect the user to the Secretary's details component
##### [EDIT]
   [_'Secretary's details' component will be opened by clicking on the table row_]

   - Above the table on the left side the user can see two icons. Both icons are disabled. In the future, the user can choose a style of rendering information about Secretaries (table or cards)
##### [EDIT]
   [_User can see 'table' and 'cards' icons in the upper left corner of the table. The user can select displaying the list of Secretaries as table/cards by clicking 'table/cards' icon_][**_Must be specified which displaying of list is default one_**]

   - Above the table, after the Search field, the user can see switcher, which switch render from active Secretaries to disabled Secretaries and back
##### [EDIT]
   [_At the top of table near 'Search' field the user can see switcher, that switches from active Secretaries to disabled Secretaries and back_]

   - The user can see the loader during the download of the secretaries
   - If the user is on the second page (or more, but not on the first) and click on the switch input or starts to search mentors, the user will get corresponding secretaries, and the current page will become the first one

##### [EDIT]
  [_If the User is on the second page (or further) of the list of Secretaries, after changing switcher's position or searching for Secretaries in 'Search' field, the current page will become first one displaying the corresponding Secretaries_]

   - During loading of secretaries - the user does not see pagination and the total quantity of secretaries
   - By sorting a specific column the corresponding arrow must be rotated 180°
   - Arrow direction downwards (Name, Surname, Email - alphabetically(sorting utf-8 strings))
   - Arrow direction upwards - depends on which column you are clicking (sorting of the corresponding column - is the opposite of what is written above)

##### [ADD]
  [_All data in other columns is moving in compliance with data in selected column_]

- User logged in as Admin
   - 'Add a secretary' button is enabled and clicking on it will redirect Admin to the 'Add Role' component
   - 'Edit' icon in the table on each row is enabled and clicking on it will redirect Admin to the 'Edit Secretary' component

#### Screens
- Active Secretaries <br/>
![Active Secretaries](https://user-images.githubusercontent.com/69029538/144264465-86893753-8b00-432f-b5ad-eba24f1684fc.png)
- Disabled Secretaries <br/>
![Disabled Secretaries](https://user-images.githubusercontent.com/69029538/144264396-95e34d35-36b5-4796-b259-3e38dc6589d4.png)
- Loader <br/>
![Loader](https://user-images.githubusercontent.com/69029538/144264632-8153b0cf-687f-4379-9a2e-b9c11c86a499.png)
- Style icons <br/>
![Style icons](https://user-images.githubusercontent.com/69029538/144257923-5795f0fc-26eb-4da6-a380-edba897ea84c.png) 
- Search field <br/>
![Search field](https://user-images.githubusercontent.com/69029538/144263246-82ed5a2c-7e79-490c-bc55-4e419c341033.png)
- Switcher <br/>
![Switcher](https://user-images.githubusercontent.com/69029538/144263413-cddd82f8-97bf-40e5-bab5-487f24aad2f6.png)
- Rows per page <br/>
![Rows](https://user-images.githubusercontent.com/69029538/144258519-221ae34b-917c-4dd9-a8f7-4a58081edf18.png)
- Add Secretary button <br/>
![Add Secretary](https://user-images.githubusercontent.com/69029538/144263596-5a8dc9cb-d7c6-4a28-aeb6-c0f509dcd501.png)
- Sort arrow <br/>
![Sort arrow](https://user-images.githubusercontent.com/69029538/144259778-467ba88b-fe11-4324-8138-93bbefbcc4f5.png)
- Edit icon <br/>
![Edit icon](https://user-images.githubusercontent.com/69029538/144258901-1eb2a893-959d-4472-a5af-4f430353aa15.png)
- Range of items <br/>
![Range of items](https://user-images.githubusercontent.com/69029538/144260160-faaf62f2-fa93-498a-b1dc-648b8437875c.png)
- Pagination <br/>
![Pagination](https://user-images.githubusercontent.com/69029538/144259899-79d46789-a190-40db-9f82-a7f8e866829a.png)

#### Errors
Description | Result
--|--
The search field is filled with any name | Secretary is not found

[EDIT]
  [_'Search' field is filled with invalid data - Secretary is not found_]

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)