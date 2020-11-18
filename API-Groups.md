[Check here](https://github.com/so2niko-students/what-f-test-b/pull/4)

- Get all groups 

url = _http://localhost:3000/api/student_groups_

Response body
```
[{ 
     “id”: int,
  "name": "string",
  "startDate": " string (YYYY-MM-DD)",
  "finishDate": " string (YYYY-MM-DD)"
},
...] 
```

- Get group by id

url = _http://localhost:3000/api/student_groups/id_

Response body
```
{
     "id": int,
     "courseId": int,
     "name": "string",
     "startDate": “string (YYYY-MM-DD)”,
     "finishDate": “string (YYYY-MM-DD)”,
     "student_ids": [ int, ...],
     "mentor_ids": [ int, ...] 
}
```

- Post group

url = _http://localhost:3000/api/student_groups_

```
in ➡️

Body object 
{
“name”: “string” 
“courseId”: int, 
“startDate”: “string (YYYY-MM-DD)”, 
“finishDate”: “string (YYYY-MM-DD)”,
“studentIds”: [ int, ...] 
}

out ⬅️

Response body
{
  "id": int,
  "courseId": int,
  "name": "string",
  "startDate": " string (YYYY-MM-DD)",
  "finishDate": " string (YYYY-MM-DD)",
  "studentIds": [int, …],
  "mentor_ids": [int, …]
}

```

- Put group

url = _http://localhost:3000/api/student_groups/id_

```
in ➡️

Body object 
{
    “name”: “string” 
    “courseId”: int, 
    “startDate”: “string (YYYY-MM-DD)”, 
    “finishDate”: “string (YYYY-MM-DD)”,
    “studentIds”: [ int, ...] 
}
```

- Delete group

url = _http://localhost:3000/api/student_groups/id_


