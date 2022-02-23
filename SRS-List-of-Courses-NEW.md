**##### List of Courses Feature**

#### Process
- All users (exept NotAssigned) can use this component
- This component shows a table with list of existing courses
- After clicking on sidebar's  tab **`courses`** - system will redirect the user to **List of Courses** feature
- The system sends a request to the server and if the request is successfully loaded, it shows **List of Courses**
- Until the courses are downloaded, instead of "List of course" component the loader is being shown
- Users, who can use this component, are able to reach the **_Course details_**
- From this component, Admin and Secretary have access to the **_Edit a course_** component
- From this component, Admin and Secretary have access to the **_Add a course_** component

#### Functions
- Feature has a main heading `Courses` over all content and info about count of displayed courses. For example "9 of 26 courses" means 9 visible in table  active courses (if the `switch-toggle disabled` is **not** checked) of all 26 active courses that exist in system
- Over the table heading there is a row with functional components: two __icon-buttons (rows and blocks)__, __search field__, __Switch-toggle `Disabled`
 button__ and __`Add a course` button__. __`Add a course` button__ is displayed only for Admin and Secretary
- **Icon-buttons (rows and blocks):**
    * Row type for displaying is chosen by default - __row-button__ is disabled, __block-button__ is enabled, table displays content in rows
    * After clicking on __block-button__ the table changes its display from rows to cards, __row-button__ becomes enabled and __block-button__ becomes disabled. New click on __row-button__ after that returns the default displaying
- **Search Field**
    * Search field is empty by default, only a placeholder value is set
    * There is an available search by course name 
    * There are no validation for input, no restrictions for count of symbols in input
- **Switch-toggle Disabled button**
    * By default button is set to the left side which means active courses are displayed in table
    * **Odd** click on button makes table content disappear and component loader is shown. The system sends a request to the server and if the request is successfully loaded, table shows list of courses which are disabled in system. Button is set to the right side
    * **Even** click on button returns the default display
- The table includes 2 columns, which are headed with 2 headings name: `Title`, `Edit`. `Title` column is displayed for all accessed users and designed with two types of arrow(down and up), default - down. `Edit` column is displayed only for Secretary and Admin.
- The default displayed sorting of list is next: lessons which were created in the last term get the last numbers and are displayed in the end of the list
- `Title` table heading is clickable and provide sorting method by UTF code:
    * in ascending way for odd click. The arrow next to the heading is rotated on 180 deg
    * in descending way for even click. The arrow next to the heading is rotated on 180 deg
- `Edit` table heading is not clickable
- Row displaying type for content includes cards (3 items in line). Each card contains name of course, "Details" button, __Edit__ icon-button
- If the system has more than 9 courses, the user can see pagination at the bottom part of screen


#### Requirements
- User logged in as Admin or Secretary
   - __Add a course__ button is enabled and redirects to the **_Add a course_** component
   - __Edit__ icon in every card or row is enabled and redirects to the **_Сourses tabs_** component. Active-tab(color of a tab is cyan #258Ba0) and relevant content are "Edit a course" 
   - __Details__ button in every card is enabled and redirects to the **_Сourses tabs_** component. Active-tab(color of a tab is cyan #258Ba0) and relevant content is "Course details" 

Courses list:

![image](https://user-images.githubusercontent.com/82518924/122248263-a31c6a80-ced0-11eb-836f-a38a7925f1c1.png)

![image](https://user-images.githubusercontent.com/83293693/134937520-dc7bd159-047c-48d9-bd28-dc5760264755.png)

![image](https://user-images.githubusercontent.com/81764858/142986520-06062211-b37e-4a6f-a96e-6ee8c1793b6f.png)


Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)
