### List of Lessons Feature

[WIP]

#### Process
- Admin, Secretaries, Mentors can use this component
- This component shows a list of existing lessons
- After clicking on the sidebar tab `Lessons` - the system will redirect the user to `List of Lessons` component
- The system sends a request to the server and if the request is successfully loaded, it shows a `Lessons`
- Until the lessons are downloaded, instead of `Lessons` component the loader is being shown
- From this component, Admin and Mentors are able to reach the `Add a lesson` and `Edit lesson` and `Filter` component

[CREATE]

[Secretary's accesses are not specified. It must be described, I think]

- From this component, all users are able to reach the `lesson details` component
- If the system has more than 10 lessons, the user can see pagination at the bottom and at the top of the screen

#### Functions
- The table includes 4 columns, which are headed with 4 headings name: `themeName`, `lessonDate`, `lessonTime`, `Edit`, that are designed with two types of arrow.
- The default sorting is next: lessons which were created in the last term get the last numbers and are displayed in the end of the list
- Every heading is clickable and provide separated sorting methods for each column:
 1. `themeName` provides sorting by UTF code
 2. `lessonDate` provides sorting by date
 3. `lessonTime` provides sorting by time
 4. `Edit` provides redirecting to the `Lessons tabs` component (where you can change marks of students).
- When user clicks the first time on the heading of a particular column, the sorting is made in ascending order. The arrow next to the heading changes its position to up (by default its position is down). The arrow is changed to down position only when user clicks the heading the second time and the sorting is made in descending order. When user clicks the heading the third time, the arrow changes its position to up, the sorting is made in ascending order.


#### Requirements
- User logged in as **Admin, Secretary, Mentor**
   - There is available search by a `lesson name` that works on the `onChange event` (when user input data via search field). By default its empty.

[CREATE]

[Add requirements about the max input quantity of symbols to the description of the search field. Now the field is haven't limited by the quantity of symbols].
 
   - Filtration by the time period in which the lesson was created is also available. By default `start date` is half a month ago date. `End date` is current date. The `start date` cannot be greater than the `end date`. After clicking on the `Filter` button, filtering is applied to the list of lessons.
  - If start date is grater than end date 'Start date can not be grater than end date error message appears, list of the lessons is not changed, `Start date` and `End date` fields are circled in red.
  - If start date and end date are in future - no lessons are displayed, 'Start date and end date can not be in future' error message appears next to the Date Picker, `Start date` and `End date` fields are circled in red, 'Lesson is not found' message appears in grid.
  - If start date and end date are empty no lessons are displayed, `Filter` button is disabled.
  - If the page is refreshed after filtering, the list of the lessons is displayed by default.

[CREATE]

[Next to the “Filter” button, make a “Reset” button, which would reset all previously selected filters]

 [DELETE]

   [- __Details__ button in every card redirects to the `Lessons tabs` component. Active-tab and relevant content is `Lesson details`]

[COMMENT]

['Details' button is absent in the New version, this requirement remains from the old version and must be removed from page]

- User logged in as Admin or Secretary
   - __Add a lesson__ button redirects the user to the `Add a lesson` component
   - Each and every **table row** is clickable and redirects to the particular `Lessons tabs` component. Active-tab (color of the tab is theme main color) and relevant content is `Lesson details`
   - __Edit__ icon in every table row redirects to the `Lessons tabs` component. Active-tab (color of the tab is theme main color) and relevant content is `Edit a lesson`

List of lessons for Admin and Mentors:

![List of lessons](https://user-images.githubusercontent.com/69029538/143485503-0b08b162-a2cd-4111-be21-216659d1554e.png)



<!--
#### Errors
Description | Result
--|--
The search field is filled with a lesson name that doesn't exist | Lesson not found
[UPDATE]
[The **date** field is filled with a lesson date that doesn't exist] | Lesson not found
[COMMENT]
[I think this is a mistake. Must be "The **search** field.....]
After clicking on `Filter` button, the `start date` greater than the `end date` | An incorrectly filled input gets a red border
-->

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)