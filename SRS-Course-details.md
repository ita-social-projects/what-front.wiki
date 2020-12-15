### Course details

#### Process
- Admin, Secretary and Mentor have access to this component from List of Courses
- This feature shows detailed information about course by course ID
- After clicking on **course card** or button **details** - system will redirect user to __Courses Tabs__ component with active Tab(_tab color: yellow_) __Course details__ and relevant content
- The system sends a request to the server and if the request is successufully loaded, it will show us Courses Tabs
- __Not Found__ component will be rendered if course with current ID doesn't exist

#### Requirements
- User must be logged in as Mentor, Secretary or Admin
- Until the courses are downloaded, inside "Course details" component the loader is being shown
- The Button __arrow__, to the left of the first tab, is enabled and redirects us to the previous component(List of Courses)
- Clicking on the __edit course details__ Tab - this tab becomes an active and shows us relevant content


![Course details](https://user-images.githubusercontent.com/72501713/101649655-32d9eb80-3a4c-11eb-803c-d3fc58ad7130.png)

![Course details loading](https://user-images.githubusercontent.com/72501713/101705623-680c2b00-3a98-11eb-8173-d6ed32d8754c.png)

#### Errors
Description | Result
--|--
Writing the wrong id in the URL address | redirect to Not Found component
description | error

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)