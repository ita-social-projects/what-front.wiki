### List of Mentors feature

#### Process
- Admin, Secretaries, Mentors have access to this feature
- This feature shows a list of all active mentors registered in the system 
- After clicking on the sidebar tab **Mentors** the system will redirect the user to the List of Mentors feature
- The system sends a request to the server and if it is successfully loaded, will show a List of Mentors
- Using this component Admin and Secretary are able to reach the **Edit mentor details** component
- Using this component Admin, Secretaries and Mentors are able to reach the **Mentor`s details** component
- Admin and Secretary have access to the **Add a mentor** component
- If the system has more than nine mentors, the user can see pagination at the bottom and at the top of the screen

#### Requirements

- User logged in as Admin, Secretary, or Mentor
   - The search field is empty by default, only a placeholder value is set. There is an available search by First and Last Mentor's name
   - After clicking in every card redirects to the **Mentor details** component
   - There are options to view the list of mentors: by list or by cards
   - The table includes 4 columns, which are headed with 4 headings name: Name, Surname, Email, Edit. Each column has sorting options by alphabet (except Edit)
   - After clicking the checkbox **"Disabled Mentors"** shows a list of mentors who are not assigned to any courses or groups
   - After clicking on the drop-down menu **"Rows"**, you can choose how many mentors will be displayed on the page
- User logged in as Admin or Secretary
   - **Add a Mentor** button redirects to the **Unassigned** feature
   - **Edit** icon in every card redirects to the **Mentor edit** component

![dropdown](https://user-images.githubusercontent.com/13970319/144134343-6a888afa-7ddc-4225-9280-238dff71458d.png)

![checkbox](https://user-images.githubusercontent.com/13970319/144134543-968571c7-df4b-4a9c-a49c-8ee459edcc8a.png)

![opt-views](https://user-images.githubusercontent.com/13970319/144134558-612b46f8-5469-4f60-a02b-a3e7e7851ce7.png)

![sorting](https://user-images.githubusercontent.com/13970319/144134579-2d53ddb3-92f7-4185-b196-a2d2d4583d26.png)

#### Errors
Description | Result
--|--
The search field is filled with a name that doesn't exist | Mentor is not found

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)