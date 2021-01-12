### Mentor details

#### Process
- Admin, Secretaries, Mentors have an access to this component from _**List of Mentors**_
- This feature shows information details about the particular mentor by mentor ID
- After clicking on **mentor card** from _**List of Mentors**_ itself or button **Details** - system will redirect Admin and Secretaries to _Mentors Tabs_ component with an active Tab(_tab color: yellow_) __Mentor details__ and relevant content
- After clicking on **mentor card** from _**List of Mentors**_ itself or button **Details** - system will redirect Mentors to _Mentors Details_ component without any tabs
- The system sends a request to the server and if the request is successfully loaded, it will show us _Mentors Tabs_ component
- __Not Found__ component will be rendered if the mentor with current ID doesn't exist

#### Requirements
- User is obliged to be logged in as Admin, Secretary, or Mentor
   - Until the mentors are downloaded, inside _**Mentor details**_ component the loader is being shown
- User logged in as Admin or Secretary
   - The Button __Arrow__, which is shown as an icon and located next to the left of the first tab, is enabled and redirects us to the previous component(_**List of Mentors**_)
   - Clicking on the __Edit mentor details__ Tab will make this tab active and show a relevant content
   - When the user is on the Edit mentor's tab and pressing the refresh button the system make an active tab of Mentor's details

For Admin and Secretaries:

![image](https://user-images.githubusercontent.com/72501713/103755013-3302e200-501e-11eb-8f1b-592e3671f950.png)

For Mentors:

![image](https://user-images.githubusercontent.com/72501713/103754970-22526c00-501e-11eb-9b19-14124bc02f8d.png)


#### Errors
Description | Result
--|--
Writing the wrong ID in the URL address | redirect to Not Found component

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)