### Course details

#### Process
- All users have access to this component from **List of Courses**
- This feature shows detailed information about course by course ID
- After clicking on **course card** or button **details** - system will redirect Admin and Secretaries to __Courses Tabs__ component with active Tab (_tab color: cyan) __Course details__ and relevant content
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

![Course details](https://user-images.githubusercontent.com/58218838/142774984-e74d61a7-f49f-4673-a528-a42ffec5c71b.jpg)
![Course details loading](https://user-images.githubusercontent.com/58218838/142775225-1b009ef5-a5a1-428c-ad7c-cf04e2b02721.jpg)

For Mentors and Students

![image](https://user-images.githubusercontent.com/58218838/142774877-f51f958c-b3a6-4732-af2d-e04ca4c18ac5.jpg)

#### Errors
Description | Result
--|--
Writing the wrong id in the URL address | redirect to Not Found component

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)