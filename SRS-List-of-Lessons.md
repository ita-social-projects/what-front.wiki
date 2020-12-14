### List of Lessons Feature

#### Process
- Admin and Mentor can use this feature
- This feature shows a list of existing lessons
- After clicking on the header's tab `Lessons` - the system will redirect the user to `List of Lessons` feature
- The system sends a request to the server and if the request is successfully loaded, it shows List of Lessons
- Until the lessons are downloaded, instead of `List of Lessons` component the loader is being shown
- Users, who can use this feature, are able to reach the `Lesson details` and `Edit lesson` features

#### Requirements
- User must be logged as **Admin or Mentor**
- Search field is empty by default. There is an available search by `lesson name` or `lessons start date`, which works on `onChange event` (when user input date via search field or date picker)
- __Add a lesson__ in the future, the button should redirect to the `Add a lesson` component
- __Edit__ icon in every card redirects to the `Lessons tabs` component. Active-tab (color of the tab is yellow) and relevant content is `Edit a lesson"`
- __Details__ button in every card redirects to the `Lessons tabs` component. Active-tab and relevant content is `Lesson details`

![List of Lessons](https://user-images.githubusercontent.com/56606870/98167952-8eb3d080-1ef2-11eb-83e1-df2320075e80.png)

#### Errors
Description | Result
--|--
description | error

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)