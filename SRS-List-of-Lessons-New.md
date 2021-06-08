### List of Lessons Feature

#### Process
- Admin, Secretaries, Mentors can use this component
- This component shows a list of existing lessons
- After clicking on the sidebar tab `Lessons` - the system will redirect the user to `List of Lessons` component
- The system sends a request to the server and if the request is successfully loaded, it shows a `Lessons`
- Until the lessons are downloaded, instead of `Lessons` component the loader is being shown
- From this component, Admin and Mentors are able to reach the `Add a lesson` and `Edit lesson` component
- From this component, all users are able to reach the `lesson details` component
- If the system has more than 10 lessons, the user can see pagination at the bottom of the screen

#### Functions
- The table includes 5 columns, which are headed with 5 headings name: `#`, `Theme Name`, `Date`, `Time`, `Edit`, that are designed with two types of arrow.
- The default sorting is next: lessons which were created in the last term get the last numbers and are displayed in the end of the list
- Every heading is clickble and provide separated sorting methods for each colunm:
 1. `#` provide sorting by numbers
 2. `Theme Name` provides sorting by UTF code
 3. `Date` provides sorting by date
 4. `Time` provides sorting by time
 5. `Edit` provides rederecting to the `Lessons tabs` component. Active-tab (color of the tab is theme main color) and relevant content is `Edit a lesson`
- When user clicks the first time on the heading of a particular column, sorting is made in descending way. The arrow next to the heading is changed only when user clicks again to the same arrow wich is rotated on 180 deg.
- `#` arrow is different from others and rotated on 180 deg already with loading the page 
- Sorting by numbers is set to default form the 1 to the last lesson, and when it change imideatly after the very first clicking and provide sorting in descending way

#### Requirements
- User logged in as **Admin, Secretary, Mentor**
   - Search field is empty by default. There is avaliable a search by a `lesson name` that works on the `onChange event` (when user input date via search field). Filtration by the time period in which the lesson was created is also available. By default `start date` is half a month ago date. `End date` is current date. The `start date` cannot be greater than the `end date`. After clicking on the `filter by period` button, filtering is applied to the list of lessons.
   - __Details__ button in every card redirects to the `Lessons tabs` component. Active-tab and relevant content is `Lesson details`
- User logged in as Admin or Secretary
   - __Add a lesson__ button redirects the user to the `Add a lesson` component
   - Each and every **table row** is clickable and redirects to the particular `Lessons tabs` component. Active-tab (color of the tab is theme main color) and relevant content is `Lesson details`
   - __Edit__ icon in every table row redirects to the `Lessons tabs` component. Active-tab (color of the tab is theme main color) and relevant content is `Edit a lesson`

For Admin and Mentors
![image](https://user-images.githubusercontent.com/56606870/105485979-65ffd380-5cb6-11eb-8bd5-46334856f348.png)

#### Errors
Description | Result
--|--
The search field is filled with a lesson name that doesn't exist | Lesson not found
The date field is filled with a lesson date that doesn't exist | Lesson not found
After clicking on `filter by period` button the `start date` greater than the `end date` | The start date is greater than the end date
After clicking on `filter by period` button one or both of the date inputs were not filled | One of the date fields is empty 

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)