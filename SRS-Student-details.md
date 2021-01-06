### Student details

#### Process
- Admin, Secretaries and Mentors have access to this component from List of Students
- This component shows detailed information about student by student ID
- After clicking on **student card** or button **details** - system will redirect user to __Student Tabs__ component with active Tab(_tab color: yellow_) __Student details__ and relevant content
- The system sends a request to the server and if the request is successufully loaded, it will show us Student Tabs
- __Not Found__ component will be rendered if student with such ID doesn't exist

#### Requirements
- User must be logged in as an Admin, Secretary or Mentor
- Until the student by id is downloaded, inside "Student details" component the loader is being shown
- Until the all groups are downloaded, inside "Student details" component the loader is being shown
- Until the groups by student id are downloaded, opposite the "**Group(s)**" the loader is being shown
- Until the lessons by student id are downloaded, opposite the "**Lesson(s)**" the loader is being shown
- The Button __arrow__, to the left of the first tab, is enabled and redirects us to the previous component(List of Students)
- Clicking on the __Edit student details__ Tab - this tab becomes an active and shows us relevant content

![Student details loading](https://user-images.githubusercontent.com/72501713/102251360-bfd1e880-3f15-11eb-84ef-093ed3aac727.png)

![Student details loaded](https://user-images.githubusercontent.com/55295369/103343193-32a19e80-4a94-11eb-9ea2-2d3645bb12d4.png)


#### Errors
Description | Result
--|--
Writing the wrong id in the URL address | redirect to Not Found component
description | error

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)