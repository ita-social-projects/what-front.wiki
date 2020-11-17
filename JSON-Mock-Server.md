### [Server Repository](https://github.com/so2niko-students/what-f-test-b)

#### How to setup server locally 
1) Clone [repository](https://github.com/so2niko-students/what-f-test-b)
2) Run `npm install`
3) Run `npm run start`
4) Server started on **localhost:3000**

### Endpoints

#### `/api/accounts/auth` 
Request Headers: 
`Content-Type: application/json`
in --> 
Request Body: 
```
{
  email: string
  password: string
}
```
out <-- 
Response headers: 
`Authorization: Bearer *JWT*`

Response Body:
```
{
    "firstName": string,
    "lastName": string,
    "role": int,
    "id": int
}
```
