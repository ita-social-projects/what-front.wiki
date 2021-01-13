### List of Students

#### Process
- This feature shows a list of all students registered in the system 
- Admin, Secretaries, Mentors access this list
- The system sends a request to the server and if the request is successfully loaded, it shows cards of all students
- Admin, Secretary, Mentor can search for a particular student by name
- From this component, Admin, Secretaries, Mentors can reach the Student's details and Edit students features
- From this component Admin and Secretaries can reach the **_Add a student_** button

#### Requirements
- User must be logged in as Admin, Secretary, Mentor
- __Search__ field is empty by default
- __Add a student__ button is enabled
- __Edit__ icon on every card is enabled
- __Details__ button on every card is enabled
- __Loader__ is rendered while a request is sent to the server
- If the system has more than nine secretaries, the user can see pagination at the bottom of the screen

![List of students](https://user-images.githubusercontent.com/47292994/101084320-764cd980-35b6-11eb-9719-b72d22a11213.png)

#### Errors
Description | Result
--|--
The search field is filled with a name that doesn't exist | Student is not found

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)