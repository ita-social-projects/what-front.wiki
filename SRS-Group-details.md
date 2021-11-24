### Group Details

#### Process
- This feature shows detailed information about the group by group ID, taken from query parameters.
- Mentor, Secretary, Admin has access to this feature
- The system sends 4 requests to the server and if all requests are successfully loaded, detailed information displays.

#### Requirements
- User must be logged in as Mentor, Secretary, Admin
- __Loader__ is rendered while a fetching group data
- __Not Found__ component is rendered if the group with current ID doesn't exist
- The Button __arrow__, to the left of the first tab, is enabled and redirects us to the **List of Groups**
- Clicking on the __Edit Group__ Tab - this tab becomes active and **Edit Group** feature is rendered

![Group details](https://user-images.githubusercontent.com/47292994/101680683-b7873280-3a69-11eb-8cff-5658ae30a6f6.png)
![Group details](https://user-images.githubusercontent.com/47292994/101680736-ccfc5c80-3a69-11eb-9219-c4f0d7b7646a.png)

#### Errors
Description | Result
--|--
Writing the wrong ID in the URL address | redirect to Not Found component

Back to [content](https://github.com/ita-social-projects/what-front/wiki/SRS)