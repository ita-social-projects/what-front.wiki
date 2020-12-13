### List of Groups Feature

#### Process
- Admin, Secretary, and Mentor can use this Feature
- This feature shows a list of existing groups
- After clicking on the header's tab `Groups` - the system will redirect the user to `List of Groups` feature
- The system sends a request to the server and if the request is successfully loaded, it shows List of Groups
- Until the groups are downloaded, instead of `List of Groups` component the loader is being shown
- Users, who can use this feature, are able to reach the `Group details` and `Edit group` features

#### Requirements
- User must be logged as **Admin, Secretary or Mentor**
- Search field is empty by default. There is an available search by `group name` or `groups start date`, which works on `onChange event` (when user input date via search field or date picker)
- __Add a group__ in the future, the button should redirect to the `Add a group` component
- __Edit__ icon in every card redirects to the `Groups tabs` component. Active-tab (color of the tab is yellow) and relevant content is `Edit a group"`
- __Details__ button in every card redirects to the `Groups tabs` component. Active-tab and relevant content is `Group details`

![List of Groups](https://user-images.githubusercontent.com/55295369/99413157-273c4e80-28fe-11eb-9eef-b6f808c1cf86.png)

#### Errors
Description | Result
--|--
description | error

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)