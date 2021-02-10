### User possibility

### Table of Contents
- [Accounts](#Accounts)
- [Attachments](#Attachments)
- [Courses](#Courses)
- [Dashboard](#Dashboard)
- [Homeworks](#Homeworks)
- [Import](#Import)
- [Lessons](#Lessons)
- [Mentors](#Mentors)
- [Schedules](#Schedules)
- [Secretaries](#Secretaries)
- [StudentGroups](#StudentGroups)
- [Students](#Students)
- [Themes](#Themes)

#### Accounts
Method | URL | Description | Admin | Secretary | Mentor | Student 
:----: | :-- | :---------- | :---: | :-------: | :----: | :-----: 
POST | `/api​/accounts​/auth` | Allows user to sign in | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:
POST | ​`/api​/accounts​/reg` | Registration of account | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:
GET | `/api​/accounts` | Registration of account | :heavy_check_mark: | :x: | :x: | :x:
GET | `/api​/accounts​/NotAssigned` | Returns all not assigned accounts | :heavy_check_mark: | :heavy_check_mark: | :x: | :x:
PUT | `/api​/accounts​/password` | Returns an updated account | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:
POST | `​/api​/accounts​/password​/forgot` | Returns a result of generating a forgot password token | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:
POST  | `​/api​/accounts​/password​/reset​/{guid}` | Returns a result of confirmed password change | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:

#### Attachments
Method | URL | Description | Admin | Secretary | Mentor | Student 
:----: | :-- | :---------- | :---: | :-------: | :----: | :-----: 
POST | `​/api​/attachments` | Create attachment | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:
POST| `​/api​/attachments/attachments` | Returns list of attachments depending on the user role | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:
GET| `​/api​/attachments​/{attachmentId}` | Returns attachments by ID | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:
DELETE | `​/api​/attachments​/{attachmentId}` | Delete attachments by ID | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:

#### Courses
Method | URL | Description | Admin | Secretary | Mentor | Student 
:----: | :-- | :---------- | :---: | :-------: | :----: | :-----: 
POST | `​/api​/courses` | Adds new course | :heavy_check_mark: | :heavy_check_mark: | :x: | :x:
GET | `​/api​/courses​/isActive` | Gets all active courses | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:
PUT | `​/api​/courses​/{id}` | Update course | :heavy_check_mark: | :heavy_check_mark: | :x: | :x:
DELETE | `/api/courses/{id}` | Delete course | :heavy_check_mark: | :heavy_check_mark: | :x: | :x:

#### Dashboard
Method | URL | Description | Admin | Secretary | Mentor | Student 
:----: | :-- | :---------- | :---: | :-------: | :----: | :-----: 
POST | `​/api​/dashboard​/studentsClassbook` | Gets classbook data of every students lesson | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:
POST | `​/api​/dashboard​/studentsResults` | Gets results of every student | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:
POST | `​/api​/dashboard​/studentClassbook​/{studentId}` | Gets classbook data of given student | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:
POST | `​/api​/dashboard​/studentResults​/{studentId}` | Gets results data of given student | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:
POST | `​/api​/dashboard​/studentGroupResults​/{courseId}` | Gets report data of student group results | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:

#### Homeworks
Method | URL | Description | Admin | Secretary | Mentor | Student 
:----: | :-- | :---------- | :---: | :-------: | :----: | :-----: 
POST | `/api​/homeworks` | Adds homework | :heavy_check_mark: | :x: | :heavy_check_mark: | :x:
GET | `​/api​/homeworks​/{id}` | Gets homework by id | :heavy_check_mark: | :x: | :heavy_check_mark: | :heavy_check_mark:
PUT | `​/api​/homeworks​/{id}` | Update homework | :heavy_check_mark: | :x: | :heavy_check_mark: | :x:

#### Import
Method | URL | Description | Admin | Secretary | Mentor | Student 
:----: | :-- | :---------- | :---: | :-------: | :----: | :-----: 
POST | `​/api/imports/groups/{coursId}` | Imports group data from .xlsx file to database | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:
POST | `​/api​/imports​/students​/{groupId}` | Imports student data from .xlsx file to database | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:
POST | `/api​/imports​/themes` | Imports student data from .xlsx file to database | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:

#### Lessons
Method | URL | Description | Admin | Secretary | Mentor | Student 
:----: | :-- | :---------- | :---: | :-------: | :----: | :-----: 
POST | `​/api​/lessons` | Adds new lesson | :heavy_check_mark: | :x: | :heavy_check_mark: | :x:
GET | `​/api​/lessons` | Gets list of all lessons | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:
POST | `​/api​/lessons​/assign` | Assinging mentor to lesson | :heavy_check_mark: | :heavy_check_mark: | :x: | :x:
PUT | `​​/api​/lessons​/{id}` | Updates given lesson | :heavy_check_mark: | :x: | :heavy_check_mark: | :x:
Disabled |
GET | `​/api​/lessons​/students​/{id}` | Returns list of lessons of exact student | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:

#### Mentors
Method | URL | Description | Admin | Secretary | Mentor | Student 
:----: | :-- | :---------- | :---: | :-------: | :----: | :-----: 
POST | `​​/api​/mentors​/{accountId}` | Assign account to mentor | :heavy_check_mark: | :heavy_check_mark: | :x: | :x:
POST | `​​/api​/mentors​/lessons` | Get filter list of lessons for mentor | :x: | :x: | :heavy_check_mark: | :x:
GET | `​​/api​/mentors​/active` | Get only active mentors | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:
GET | `​​/api​/mentors​/{id}` | Get mentor information by mentor ID | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:
DELETE | `​/api​/mentors​/{id}` | Disabling of mentor account | :heavy_check_mark: | :heavy_check_mark: | :x: | :x:
GET | `​/api​/mentors` | Gets list of all mentors | :heavy_check_mark: | :heavy_check_mark: | :x: | :x:
PUT | `/api​/mentors​/{mentorId}` | Update of mentor | :heavy_check_mark: | :heavy_check_mark: | :x: | :x:
GET | `​/api​/mentors​/{id}​/groups` | Gets all of the mentor's study group | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:
GET | `​/api​/mentors​/{id}​/courses` | Gets all of the mentor's courses | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:
GET | `​/api​/mentors​/{id}​/lessons` | Returns list of lessons for mentor | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:

#### Schedules
Method | URL | Description | Admin | Secretary | Mentor | Student 
:----: | :-- | :---------- | :---: | :-------: | :----: | :-----: 
POST | `​​​/api​/schedules` | Add new schedule | :heavy_check_mark: | :heavy_check_mark: | :x: | :x:
GET | `​​​​/api​/schedules` | Gets all schedules | :heavy_check_mark: | :heavy_check_mark: | :x: | :x:
GET | `/api/schedules/{id}` | Get event occurrence by ID | :heavy_check_mark: | :heavy_check_mark: | :x: | :x:
POST | `/api/schedules/events` | Returns the list of events depending on the filtering rules set | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:
PUT | `​​​​​/api​/schedules​/{scheduleId}` | Updates schedule | :heavy_check_mark: | :heavy_check_mark: | :x: | :x:
DELETE | `​​​​​/api​/schedules​/{scheduleId}` | Deletes exact schedule | :heavy_check_mark: | :heavy_check_mark: | :x: | :x:
Disabled |
GET | `​​​​/api​/schedules​/{studentGroupId}​/groupSchedule` | Returns schedules of exact student group | :heavy_check_mark: | :heavy_check_mark: | :x: | :x:


#### Secretaries
Method | URL | Description | Admin | Secretary | Mentor | Student 
:----: | :-- | :---------- | :---: | :-------: | :----: | :-----: 
POST | `​​​​/api​/secretaries​/{accountId}` | Gives secretary role to account and creates secretary entity | :heavy_check_mark: | :x: | :x: | :x:
GET| `​​​​/api​/secretaries` | Gets all secretaries | :heavy_check_mark: | :heavy_check_mark: | :x: | :x:
GET| `​​​​/api​/secretaries/active` | Gets only active secretaries | :heavy_check_mark: | :heavy_check_mark: | :x: | :x:
PUT | `​​​​​/api​/secretaries​/{secretaryId}` | Updates exact secretary entity | :heavy_check_mark: | :x: | :x: | :x:
DELETE | `​​​​​/api​/secretaries​/{secretaryId}` | Disable secretary entity | :heavy_check_mark: | :x: | :x: | :x:

#### StudentGroups
Method | URL | Description | Admin | Secretary | Mentor | Student 
:----: | :-- | :---------- | :---: | :-------: | :----: | :-----: 
POST | `​​​​​/api​/student_groups` | Adding of new student group | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:
GET | `​​​​​/api​/student_groups` | Gets all student groups | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:
PUT | `​/api​/student_groups​/{id}` | Updates given student group | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:
GET | `​/api​/student_groups​/{id}` | Gets student group | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:
GET | `​/api​/student_groups​/{id}​/homeworks` | Gets all homeworks of student group | :heavy_check_mark: | :x: | :heavy_check_mark: | :x:
Disabled |
GET | `​​/api​/student_groups​/dates` | Gets student groups between dates | :heavy_check_mark: | :heavy_check_mark: | :x: | :x:

#### Students
Method | URL | Description | Admin | Secretary | Mentor | Student 
:----: | :-- | :---------- | :---: | :-------: | :----: | :-----: 
POST | `/api​/students​/{accountId}` | Addition of new student | :heavy_check_mark: | :heavy_check_mark: | :x: | :x:
GET | `/api​/students​/{id}` | Get student information by student ID | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:
DELETE | `/api​/students​/{id}` | Disabling of student | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:
GET | `/api​/students` | Get all students | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:
:new: GET | `/api/students/{id}/lessons` | Returns list of lessons of exact student | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:
GET | `/api​/students​/active` | Get only active students | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:
GET | `/api​/students​/{id}​/groups` | Gets all of the student's study group | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:
PUT | `/api​/students​/{studentId}` | Updates student | :heavy_check_mark: | :heavy_check_mark: | :x: | :x:

#### Themes
Method | URL | Description | Admin | Secretary | Mentor | Student 
:----: | :-- | :---------- | :---: | :-------: | :----: | :-----: 
GET | `/api​/themes` | Get all themes | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:
POST | `/api​/themes` | Addition of new theme | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:
PUT | `/api​/themes​/{themeId}` | Update of existing theme | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:
DELETE | `/api​/themes​/{themeId}` | Deletion of theme | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:

Back-end endpoints [Wiki](https://github.com/ita-social-projects/WhatBackend/wiki/Endpoint-accessibility)

Back to [Main content](https://github.com/ita-social-projects/what-front/wiki/SRS)