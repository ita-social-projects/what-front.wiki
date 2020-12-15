### Mentor details

#### Process
- Admin, Secretary have an access to this component from _**List of Mentors**_
***
- This feature shows detailized information about the particular mentor by mentor ID
- After clicking on **mentor card** from _**List of Mentors**_ itself or button **Details** - system will redirect user to _Mentors Tabs_ component with an active Tab(_tab color: yellow_) __Mentor details__ and relevant content
- The system sends a request to the server and if the request is successufully loaded, it will show us _Mentors Tabs_ component
- __Not Found__ component will be rendered if the mentor with current ID doesn't exist

#### Requirements
- User is obliged to be logged in as Secretary or Admin
- Until the mentors are downloaded, inside _**Mentor details**_ component the loader is being shown
- The Button __Arrow__, which is shown as an icon and located next to the left of the first tab, is enabled and redirects us to the previous component(_**List of Mentors**_)
- Clicking on the __Edit mentor details__ Tab will make this tab an active and show a relevant content


#### Errors
Description | Result
--|--
description | error

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)