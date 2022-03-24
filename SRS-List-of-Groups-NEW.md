# List of Groups (new)  Feature

## Process

* Admin, Secretary, and Mentor can use this Feature
* This feature shows a list of existing groups
* After clicking on the 'Groups' header's tab - the system will redirect the user to 'List of Groups' feature
* The system sends a request to the server and if the request is successfully loaded, it shows 'List of Groups'
* Until the groups are downloaded, instead of 'List of Groups' component the loader is being shown
* From this component Admin, Secretary, Mentor can reach the 'Group details' component
* From this component Admin, Secretary, Mentor can reach the 'Edit group' component
* If the system has more than nine groups, the user can see pagination at the bottom center of the screen

## Functions

* The table includes 5 columns, which are headed with 5 heading names: 'Group Name', 'Quantity of students' (in this group), 'Date of Start', 'Date of finish', 'Edit`, that are designed with two types of arrow.
* The default sorting is next: groups with biggest index (serial number of the element) are displayed in the end of the list
* Every heading is clickable and provide separated sorting methods for each column:

1. 'Group Name' provides sorting by alphabet. 
2. 'Quantity of Students' provides sorting by quantity of students in this group.
3. 'Date of start' provides sorting by date.
4. Date of finish provides sorting by date.

* When user clicks the first time on the heading of a particular column, sorting is made in ascending way. The arrow next to the heading is changed only when user clicks again to the same arrow which is rotated on 180 deg. When user clicks the second time on the heading of a particular column, sorting is made in descending way. When user clicks the third time on the heading of a particular column, sorting is made in ascending way.
* Sorting by numbers is set to default from the 1 to the last group, and when it changes immediately after the first clicking and provide sorting in ascending way. When user clicks the second time on the heading of a particular column, sorting is made in descending way. When user clicks the third time on the heading of a particular column, sorting is made in ascending way.
* Sorting is made by default after page refresh: groups with biggest index (serial number of the element) are displayed in the end of the list.

## Requirements

* User must be logged as `Admin`, `Secretary` or `Mentor`
* 'Search' field is empty by default, only 'Group's name' placeholder value is set. There is an available search by group name, which works on onChange event (when user input date via search field or date picker).
* '__Add a group__' in the future, the 'Add a group' button should redirect to the 'Add a group' component

[ADD] [“Upload Group(s)” button if it relevant and describe its functionality]

* __Search by 'groups__ start date' is in process now, so it will be available in the future. Now it's NOT working correctly.
* '__Edit__' icon in every row redirects to the 'Group Tabs' component. Active-tab (color of the tab is yellow) and relevant content is 'Edit a group'
[ADD] ['Edit' icon to the mockup ].

* '__Details__'  in every row is available by clicking on this row and redirects to the 'Group Tabs' component. Active-tab and relevant content is 'Group details'.
* User can choose how many groups will be displayed on the page after clicking the 'Rows' drop-down menu (9, 27, 45, 72 or 99).
* There are options to view the list of groups: by list or by cards.

List view of groups:

![List view](
![Screenshot_1](https://user-images.githubusercontent.com/97453653/159965144-1b6862d4-2ad8-46d6-8306-36dc1bc6daac.jpg)
)

Block view of groups:

![Block view](
![Screenshot_2](https://user-images.githubusercontent.com/97453653/159965193-5c61e572-c22e-447c-a2ab-bcbf04c1aa62.jpg)
)

## Errors

#### Errors
Description | Result
--|--
The search field is filled with a Group name that doesn't exist | Group not found

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)