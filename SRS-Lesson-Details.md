### Lesson details

#### Process
- Admin, Secretary, Mentor have an access to this feature from _**List of Lessons**_
- This feature shows detailed information about the particular lesson by lesson ID
- After clicking on **lesson card** from _**List of Lessons**_ itself or button **Details** - system will redirect the user to _Lesson Details_ feature with relevant content, which includes:
   - **Lesson Theme**
   - **Mentor name**  - its value is clickable and leads to the **Mentor details** feature
   - **Group name**  - its value is clickable and leads to the **Group details** feature
   - **Lesson Date/Time**
   - **Classbook**  
   - _**Full Student`s Name**_ (_first column_): every student's name which is related to the Group name that was filled in during a lesson creating, is clickable and leads to the **Student details** feature
   - _**Mark**_ (_second column_): the mark of the particular student is shown in case there was filled in one before during a lesson creating, and by default meaning or in case the input "number" was not filled in before during a lesson creating, an empty field will remind
   - _**Presence**_ (_third column_): the presence of the particular student resembles an **Icon** **_"Present"_** in case the input "checkbox" was checked before doing a lesson creating; and by default meaning or in case the input "checkbox" was not checked before doing a lesson creating, an **Icon** **_"Absent"_** will resemble
- __Not Found__ component will be rendered if the lesson with current ID doesn't exist

#### Requirements
- User is obliged to be logged in as Admin, Secretary, Mentor
- While the system processes a request, the user can see the loader
- Cancel button is enabled. Clicking on button **Cancel** redirects the user to _**List of Lessons**_ feature

<img width="929" alt="lesson-details-2-3-4" src="https://user-images.githubusercontent.com/62800248/121657008-b41c4480-caa8-11eb-9e41-15720a533709.png">

### Old design
![image](https://user-images.githubusercontent.com/56606870/103761182-f1266b80-501e-11eb-8628-ca1a658b153e.png)

#### Errors
Description | Result
--|--
Writing the wrong ID in the URL address	| redirect to Not Found component

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)