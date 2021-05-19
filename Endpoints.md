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
- Deletes single category
- If method is successfull status 204 is returned with no content

## `/api/group/1/category/all`
- Method: DELETE
- Deletes all categories
- If method is successfull status 204 is returned with no content


# Thread endpoints

Following endpoints are valid:
## `/api/group/1/thread/all`
- Method: GET
- If method is successfull status 200 is returned along with JSON
```json
{
     "_embedded": {
          "threadList": [
               {
                    "thread_id": 1,
                    "title": "ThreadTitle",
                    "creator_id": 1,
                    "cat_id": 1,
                    "last_reply_author_id": 1,
                    "creation_timestamp": "2021-04-18T20:02:37.987+00:00",
                    "last_reply_timestamp": "2021-04-18T20:02:37.987+00:00",
                    "_links": {
                         "self": {
                              "href": "http://localhost:8080/api/group/1/thread/1"
                         },
                         "threads": {
                              "href": "http://localhost:8080/api/group/1/thread/all"
                         }
                    }
               }
          ]
     },
     "_links": {
          "self": {
               "href": "http://localhost:8080/api/group/1/thread/all"
          }
     }
}
```

## `/api/group/1/thread/1`
- Method: GET
- If method is successfull status 200 is returned along with JSON 
```json
{
     "thread_id": 1,
     "title": "ThreadTitle",
     "creator_id": 1,
     "cat_id": 1,
     "last_reply_author_id": 1,
     "creation_timestamp": "2021-04-18T20:02:37.987+00:00",
     "last_reply_timestamp": "2021-04-18T20:02:37.987+00:00",
     "_links": {
          "self": {
               "href": "http://localhost:8080/api/group/1/thread/1"
          },
          "thread": {
               "href": "http://localhost:8080/api/group/1/thread/all"
          }
     }
}
```

## `/api/group/1/thread`
- Method: POST
- As request expected is JSON. Example:
```json
{
     "category_id":"4",
     "creation_timestamp":"2012-04-23T18:25:43.511Z",
     "creator_id":"15",
     "cat_id": 1,
     "last_reply_author_id":"16",
     "last_reply_timestamp":"2012-04-23T18:25:43.511Z",
     "title":"rowerek",
     "group_id":"6"
}
```
- If method is successfull status 201 is returned along with JSON 
```json
{
    "thread_id": 2,
    "title": "rowerek",
    "creator_id": 15,
    "cat_id": 4,
    "last_reply_author_id": 16,
    "creation_timestamp": "2012-04-23T18:25:43.511+00:00",
    "last_reply_timestamp": "2012-04-23T18:25:43.511+00:00"
}
```

## `/api/group/1/thread/2`
- Method: PUT
- As request expected is JSON. Example:
```json
{
     "category_id":"4",
     "creation_timestamp":"2012-04-23T18:25:43.511Z",
     "creator_id":"15",
     "cat_id": 4,
     "last_reply_author_id":"16",
     "last_reply_timestamp":"2012-04-23T18:25:43.511Z",
     "title":"nowy rowerek",
     "group_id":"6"
}
```
- If method is successfull status 200 is returned along with JSON 
```json
{
    "thread_id": 2,
    "title": "nowy rowerek",
    "creator_id": 15,
    "category_id": 4,
    "last_reply_author_id": 16,
    "creation_timestamp": "2012-04-23T18:25:43.511+00:00",
    "last_reply_timestamp": "2012-04-23T18:25:43.511+00:00"
}
```

## `/api/group/1/thread/3`
- Method: DELETE
- Deletes one thread
- If method is successfull status 204 is returned with no content

## `/api/group/1/thread/all`
- Method: DELETE
- Deletes all threads
- If method is successfull status 204 is returned with no content

# Group endpoints

Following endpoints are valid:
## `/api/group/all`
- Method: GET
- If method is successfull status 200 is returned along with JSON
```json
{
  "_embedded": {
    "groupList": [
      {
        "id": 1,
        "name": "Group1",
        "creation_timestamp": "2021-04-18T15:33:27.710+00:00",
        "_links": {
          "self": {
            "href": "http://localhost:8080/api/group/1"
          },
          "categories": {
            "href": "http://localhost:8080/api/group/all"
          }
        }
      }
    ]
  },
  "_links": {
    "self": {
      "href": "http://localhost:8080/api/group/all"
    }
  }
}
```

## `/api/group/1`
- Method: GET
- If method is successfull status 200 is returned along with JSON 
```json
{
  "id": 1,
  "name": "Group1",
  "creation_timestamp": "2021-04-18T15:33:27.710+00:00",
  "_links": {
    "self": {
      "href": "http://localhost:8080/api/group/1"
    },
    "categories": {
      "href": "http://localhost:8080/api/group/all"
    }
  }
}
```

## `/api/group`
- Method: POST
- As request expected is JSON. Example:
```json
{
  "name" : "GroupNew",
  "creation_timestamp": "2021-04-18T15:33:27.710+00:00"
}
```
- If method is successfull status 201 is returned along with JSON 
```json
{
  "id":1,
  "name":"GroupNew",
  "creation_timestamp":"2021-04-18T15:33:27.710+00:00",
  "_links": {
    "self": {
      "href": "http://localhost:8080/api/group/1"
    },
    "categories": {
      "href": "http://localhost:8080/api/group/all"
    }
  }
}
```

## `/api/group/2`
- Method: PUT
- As request expected is JSON. Example:
```json
{
  "name" : "GroupUpdated",
  "creation_timestamp": "2021-04-18T15:33:27.710+00:00"
}
```
- If method is successfull status 201 is returned along with JSON 
```json
{
  "id":2,
  "name":"GroupUpdated",
  "creation_timestamp":"2021-04-18T15:33:27.710+00:00",
  "_links": {
    "self": {
      "href": "http://localhost:8080/api/group/2"
    },
    "categories": {
      "href": "http://localhost:8080/api/group/all"
    }
  }
}
```

## `/api/group/2`
- Method: DELETE
- Deletes one thread
- If method is successfull status 204 is returned with no content

## `/api/group/all`
- Method: DELETE
- Deletes all groups
- If method is successfull status 204 is returned with no content

# Avatar endpoints

Following endpoints are valid:
## `/api/avatar`
- Method: GET
- If currently logged user has an avatar, it is returned, 
otherwise we get error message as a JSON
```json
{
    "statusCode": 404,
    "timestamp": "2021-05-19T09:04:50.478+00:00",
    "message": "User does not have an avatar",
    "description": "uri=/api/avatar"
}
```
## `/api/avatar`
- Method: POST
- If currently logged user does not have an avatar, and sends an image
 via multipart form, avatar for him is saved,
otherwise we get error message as a JSON
```json
{
    "statusCode": 404,
    "timestamp": "2021-05-19T09:04:50.478+00:00",
    "message": "User already has an avatar",
    "description": "uri=/api/avatar"
}
```
![post](https://user-images.githubusercontent.com/68966632/118790313-eebe0300-b895-11eb-9930-393041a2982a.png)
## `/api/avatar`
- Method: PUT
- If currently logged user has an avatar, and sends an image
 via multipart form, new avatar for him is saved,
otherwise when he does not have his previous avatar we get error message as a JSON
```json
{
    "statusCode": 404,
    "timestamp": "2021-05-19T09:04:50.478+00:00",
    "message": "User does not have an avatar",
    "description": "uri=/api/avatar"
}
```
![PUT](https://user-images.githubusercontent.com/68966632/118790578-32187180-b896-11eb-8f3b-992c7d20d4a2.png)
## `/api/avatar`
- Method: DELETE
- Deletes user's avatar
- If method is successfull status 204 is returned with no content,
otherwise when user did not have an avatar, error is returned
```json
{
    "statusCode": 404,
    "timestamp": "2021-05-19T09:04:50.478+00:00",
    "message": "User does not have an avatar",
    "description": "uri=/api/avatar"
}
```