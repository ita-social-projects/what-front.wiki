- Get all lessons

url = _http://localhost:3000/api/lessons_

Response body
```
[
{
  “id”: int,
  "themeName": "string",
  “mentorId”: int,
  "lessonDate": “string (YYYY-MM-DD HH:MM:SS)”}
}
...
]
```

- Get lesson by student`s id

url = _http://localhost:3000/api/lessons/students/id_

```
[
  {
      "themeName": "string",
      "id": int,
      "presence": bool (true/false),
      "mark": int,
      "comment": "string",
      "studentGroupId": int,
      "lesson_date": “string (YYYY-MM-DD HH:MM:SS)”
  }
...
]
```

- Post lessons

url = _http://localhost:3000/api/lessons_

```
in ➡️

Body object 
{
    
  "themeName": "string",
  "mentorId": int,
  "groupId": int,
  "lessonVisits": [
    {
      "studentId": int,
      "studentMark": int,
      "presence": bool(true/false),
      "comment": "string"
    },
  …],
  "lessonDate": “string (YYYY-MM-DD HH:MM:SS)”
}

```

- Put lesson

url = _http://localhost:3000/api/lessons/id_

```
in ➡️

Body object 
{
  "lessonVisits": [
    {
      "studentId": int,
      "studentMark": int,
      "presence": bool (true/false),
      "comment": "string"
    }
  ],
  "themeName": "string",
  "mentorId": int,
  "lessonDate": “string (YYYY-MM-DD HH:MM:SS)”
}

```

- Delete lesson

url = _http://localhost:3000/api/lessons/id_
