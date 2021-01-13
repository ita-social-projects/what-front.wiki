### List of Lessons Feature

#### Process
- Admin, Secretaries, Mentors can use this component
- This component shows a list of existing lessons
- After clicking on the header's tab `Lessons` - the system will redirect the user to `List of Lessons` component
- The system sends a request to the server and if the request is successfully loaded, it shows a List of Lessons
- Until the lessons are downloaded, instead of `List of Lessons` component the loader is being shown
- From this component, Admin and Mentors are able to reach the `Add a lesson` and `Edit lesson` component
- From this component, all users are able to reach the `lesson details` component
- If the system has more than twelve lessons, the user can see pagination at the bottom of the screen

#### Requirements
- User logged in as **Admin, Secretary, Mentor**
   - Search field is empty by default. There is an available search by `lesson name` or `lessons start date`, which works on `onChange event` (when user input date via search field or date picker)
   - __Details__ button in every card redirects to the `Lessons tabs` component. Active-tab and relevant content is `Lesson details`
- User logged in as Admin or Secretary
   - __Add a lesson__ button redirects the user to the `Add a lesson` component
   - __Edit__ icon in every card redirects to the `Lessons tabs` component. Active-tab (color of the tab is yellow) and relevant content is `Edit a lesson`

For Admin and Mentors

![image](https://user-images.githubusercontent.com/72501713/103757891-7c553080-5022-11eb-9c22-5900af7fa392.png)

For Secretaries

![image](https://user-images.githubusercontent.com/72501713/103757953-9262f100-5022-11eb-930c-3d321530f49d.png)

#### Errors
Description | Result
--|--
The search field is filled with a lesson name that doesn't exist | Lesson not found

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)