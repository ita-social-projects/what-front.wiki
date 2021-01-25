# Sidebar Feature

## Process
* Everyone can use this Feature
* This feature shows a navigation tabs
* The list of tabs differs depending on the role
* Here is a list of the tabs available for each role
  - admin: Students, Mentors, Secretaries, Lessons, Groups, Courses, Schedule, Assigment
  - secretary: Students, Mentors, Secretaries, Lessons, Groups, Courses, Schedule, Assigment
  - mentor: Students, Mentors, Lessons, Groups, Courses, Schedule
  - student: Courses, Schedule, Support
* After clicking on any of the elements the system redirects to the page depending on the selected tab
* The system sends a request to the server and if it's successfully loaded, it shows the page of the selected tab

## Functions
* When user hover on some of the tabs it's highlighted in accent color
* When user clicks on some of the tabs it's stay highlighted in accent color
* Displaying of sidebar depends on resolution
  - it fixed at 1920 pixels and more
  ![](https://user-images.githubusercontent.com/32390003/105337206-d0dfda80-5be2-11eb-85f1-096a83d9c656.jpg)
  - from 769px to 1919px it hides up to icons and user can hover over the visible part of it to open
  ![](https://user-images.githubusercontent.com/32390003/105337432-13a1b280-5be3-11eb-9249-e81b4c9cb7e7.jpg)
  - to 768px it completely hides and the menu icon displays in the header. After clicking on icon the sidebar opens
  ![](https://user-images.githubusercontent.com/32390003/105337483-25835580-5be3-11eb-9465-0de8c531a8c1.jpg)
  ![](https://user-images.githubusercontent.com/32390003/105337524-316f1780-5be3-11eb-89c1-0f0a3c4f6bca.jpg)
  

## Requirements
* User must be logged as `Admin`, `Secretary`, `Mentor` or `Student`
* No highlighted tab by default