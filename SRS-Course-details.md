### Course details

#### Process
- All users have access to this component from **List of Courses**
- This feature shows detailed information about course by course ID
- After clicking on **course card** or button **details** - system will redirect Admin and Secretaries to __Courses Tabs__ component with active Tab (_tab color: yellow_) __Course details__ and relevant content
- After clicking on **course card** or button **details** - system will redirect Mentor and Student to **_Course Details_** component
- The system sends a request to the server and if the request is successfully loaded, it will show us Courses Tabs (for Admin and Secretaries) and will show us Course Details component (for Mentors and Students)
- __Not Found__ component will be rendered if course with current ID doesn't exist

#### Requirements
- User logged in as an Admin, Secretary, Mentor, Student
   - Until the courses are downloaded, inside "Course details" component the loader is being shown
- User logged in as an Admin or Secretary
   - The Button __arrow__, to the left of the first tab, is enabled and redirects us to the previous component(List of Courses) - for Admin and Secretaries
   - Clicking on the __edit course details__ Tab - this tab becomes active and shows us relevant content

For Admin and Secretaries

![Course details](https://user-images.githubusercontent.com/72501713/101649655-32d9eb80-3a4c-11eb-803c-d3fc58ad7130.png)
![Course details loading](https://user-images.githubusercontent.com/72501713/101705623-680c2b00-3a98-11eb-8173-d6ed32d8754c.png)

For Mentors and Students

![image](https://user-images.githubusercontent.com/72501713/103757010-364b9d00-5021-11eb-8d1a-bece4b458f38.png)

#### Errors
Description | Result
--|--
Writing the wrong id in the URL address | redirect to Not Found component

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)