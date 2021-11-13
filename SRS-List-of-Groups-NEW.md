# List of Groups (new)  Feature

## Process

* Admin, Secretary, and Mentor can use this Feature
* This feature shows a list of existing groups
* After clicking on the header's tab Groups - the system will redirect the user to List of Groups feature
* The system sends a request to the server and if the request is successfully loaded, it shows List of Groups
* Until the groups are downloaded, instead of List of Groups component the loader is being shown
* From this component, Admin, Secretary, Mentor can reach the Group details component
* From this component, Admin, Secretary, Mentor can reach the Edit group component
* If the system has more than twelve groups, the user can see pagination at the top of the screen

## Functions

* The table includes 5 columns, which are headed with 5 headings name: `  Group Name, Quantity of students (in this group) , Date of Start, 
[ADD “Date of finish” ]  Edit`, that are designed with two types of arrow.

* The default sorting is next: groups with biggest index (serial number of the element) are displayed in the end of the list
* Every heading is clickable and provide separated sorting methods for each colunm:

1. Group Name provides sorting by alphabet  
2. Quantity of Students provides sorting by quantity of students in this group
3. Date of start provides sorting by date

[DELETE]
[4. Edit provides redirecting to the Groups tabs component. Active-tab (color of the tab is theme main color) and relevant content is Edit a group]

[CREATE] 
[4. Date of finish provides sorting by date]

* When user clicks the first time on the heading of a particular column, sorting is made in descending way. The arrow next to the heading is changed only when user clicks again to the same arrow wich is rotated on 180 deg.
* Sorting by numbers is set to default form the 1 to the last group, and when it change imideatly after the first clicking and provide sorting in descending way.

## Requirements

* User must be logged as `Admin`, `Secretary` or `Mentor`
* Search field is empty by default. There is an available search by group name, which works on onChange event (when user input date via search field or date picker).
* __Add a group__ in the future, the button should redirect to the Add a group component

[ADD] [“Upload Group(s)” button to the “Requirements” partition if it relevant and describe its functionality]

* __Search by groups__ start date is in process now , so it will be avaliable in the future. Now it's NOT working correctly.
* __Edit__ icon in every row redirects to the Groups tabs component. Active-tab (color of the tab is yellow) and relevant content is Edit a group
[ADD Edit icon to the mock up ]

* __Details__  in every row is avaliable by clicking on this row and redirects to the Groups tabs component. Active-tab and relevant content is Group details

![image](https://user-images.githubusercontent.com/82518924/122246875-964b4700-cecf-11eb-8dde-ecc10659a3e6.png)


## Errors

#### Errors
Description | Result
--|--
The search field is filled with a Group name that doesn't exist | Group not found

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)