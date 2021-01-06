### Lesson details

#### Process
- Admin, Secretaries and Mentors have an access to this feature from _**List of Lessons**_
***
- This feature shows detailed information about the particular lesson by lesson ID
- After clicking on **lesson card** from _**List of Lessons**_ itself or button **Details** - system will redirect user to _Lesson Details_ feature with a relevant content, which includes:
1. **Lesson Theme**
2. **Mentor name**  - its value is clicable and leads to the **Mentor details** feature
3. **Group name**  - its value is clicable and leads to the **Group details** feature
4. **Lesson Date/Time**
5. **Classbook** - every student's name in the first column is clicable and leads to the **Student details** feature
- The system sends a request to the server and if the request is not successufully loaded, loader will be shown
- __Not Found__ component will be rendered if the lesson with current ID doesn't exist
- Clicking on button **Cancel** redirects user to _**List of Lessons**_ feature

#### Requirements
- User is obliged to be logged in as Admin, Secretary or Mentor
***
![image](https://user-images.githubusercontent.com/56606870/103761182-f1266b80-501e-11eb-8628-ca1a658b153e.png)

#### Errors
Description | Result
--|--
description | error

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)