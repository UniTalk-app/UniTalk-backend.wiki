# Auth endpoints
There are 2 endpoints, one for logging in and one for registering. Login sends as respone JWT token which will be used by all endpoints to authorize

Following endpoints are valid:
## `/api/auth/register`
- Method: POST
- As request expected is JSON. Example:
```json
{
    "username": "user",
    "firstName": "name",
    "lastName": "last",
    "email": "a@a.com",
    "password": "test"
}
```
- If user was registered correctly, status 200 is returned along with JSON:
```json
{
    "message": "User registered successfully!"
}
```


## `/api/auth/login`
- Method: POST
- As request expected is JSON:
```json
{
    "username": "user",
    "password": "test"
}
```
- If user logged in correctly, status 200 is returned along with JSON:
```json
{
    "token": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ1c2VyIiwiaWF0IjoxNjE4NDg4MTk0LCJleHAiOjE2MTg1NzQ1OTR9.UfIWBw7UzR8Efknyco0b3xFGFqtJBmBpXGk_gw5RDBOcI_TMLXEgvpM0MLe6gXGZWTWK-t9xIYpXe0u-ozA2uw",
    "type": "Bearer",
    "id": 2,
    "username": "user",
    "email": "a@a.com",
    "roles": [
        "ROLE_USER"
    ]
}
```
## Using JWT token
If one want to use received token, it has to be written to request header, under `Authorization` field, starting with phrase "Bearer". Example:
```
Authorization: Bearer eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ1c2VyIiwiaWF0IjoxNjE4NDg4MTk0LCJleHAiOjE2M
```
# Category endpoints

Following endpoints are valid:
## `/api/group/1/category/all`
- Method: GET
- If method is successfull status 200 is returned along with JSON
```json
{
  "_embedded": {
    "categoryList": [
      {
        "id": 1,
        "name": "CAT1",
        "creation_timestamp": "2021-04-18T15:33:27.710+00:00",
        "_links": {
          "self": {
            "href": "http://localhost:8080/api/group/1/category/1"
          },
          "categories": {
            "href": "http://localhost:8080/api/group/1/category/all"
          }
        }
      }
    ]
  },
  "_links": {
    "self": {
      "href": "http://localhost:8080/api/group/1/category/all"
    }
  }
}
```

## `/api/group/1/category/1`
- Method: GET
- If method is successfull status 200 is returned along with JSON 
```json
{
  "id": 1,
  "name": "CAT1",
  "creation_timestamp": "2021-04-18T15:33:27.710+00:00",
  "_links": {
    "self": {
      "href": "http://localhost:8080/api/group/1/category/1"
    },
    "categories": {
      "href": "http://localhost:8080/api/group/1/category/all"
    }
  }
}
```

## `/api/group/1/category`
- Method: POST
- As request expected is JSON. Example:
```json
{
  "name" : "CatNew",
  "creation_timestamp": "2021-04-18T15:33:27.710+00:00"
}
```
- If method is successfull status 201 is returned along with JSON 
```json
{
  "id":3,
  "name":"CatNew",
  "creation_timestamp":"2021-04-18T15:33:27.710+00:00",
  "_links": {
    "self": {
      "href": "http://localhost:8080/api/group/1/category/3"
    },
    "categories": {
      "href": "http://localhost:8080/api/group/1/category/all"
    }
  }
}
```

## `/api/group/1/category/3`
- Method: PUT
- As request expected is JSON. Example:
```json
{
  "name" : "CatUpdated",
  "creation_timestamp": "2021-04-18T15:33:27.710+00:00"
}
```
- If method is successfull status 201 is returned along with JSON 
```json
{
  "id":3,
  "name":"CatUpdated",
  "creation_timestamp":"2021-04-18T15:33:27.710+00:00",
  "_links": {
    "self": {
      "href": "http://localhost:8080/api/group/1/category/3"
    },
    "categories": {
      "href": "http://localhost:8080/api/group/1/category/all"
    }
  }
}
```

## `/api/group/1/category/3`
- Method: DELETE
- If method is successfull status 204 is returned with no content
