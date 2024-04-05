### All endpoints that require authentication

All endpoints that require a current user to be logged in.

- Request: endpoints that require authentication
- Error Response: Require authentication

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Authentication required"
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

- Request: endpoints that require proper authorization
- Error Response: Require proper authorization

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Forbidden"
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/session
  - Body: none

- Successful Response when there is a logged in user

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      }
    }
    ```

- Successful Response when there is no logged in user

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "user": null
    }
    ```


### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/session
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      }
    }
    ```

- Error Response: Invalid credentials

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Invalid credentials"
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/users
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "secret password"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      }
    }
    ```

- Error response: User already exists with the specified email

  - Status Code: 500
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User already exists",
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

- Error response: User already exists with the specified username

  - Status Code: 500
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User already exists",
      "errors": {
        "username": "User with that username already exists"
      }
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ``` 

## SONGS

### Get all Songs

Returns all the songs.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/songs
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Songs": [
        {
          "id": 1,
          "title": "Walkman",
          "genere": "Hip-hop",
          "songUrl": "song URL",
          "userId": 1,
          "songImage": "song image",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        }
      ]
    }
    ```  

### Get all Songs of the Current User

Returns all the songs of the current user.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/songs/currentUser
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Songs": [
        {
          "id": 1,
          "title": "Walkman",
          "genere": "Hip-hop",
          "songUrl": "song URL",
          "userId": 1,
          "songImage": "song image",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        }
      ]
    }
    ```  
### Get details of a Song from an id

Returns the details of a song specified by its id.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/songs/:songId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
          "id": 1,
          "title": "Walkman",
          "genere": "Hip-hop",
          "songUrl": "song URL",
          "userId": 1,
          "songImage": "song image",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        }
    ```

- Error response: Couldn't find a Song with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Song couldn't be found"
    }
    ```


### Upload New Song

Creates and returns a new song.

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/songs/upload
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "title": "Walkman",
      "genere": "Hip-hop",
      "songUrl": "song URL",
      "userId": 1,
      "songImage": "song image",
    }
    ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "title": "Walkman",
      "genere": "Hip-hop",
      "songUrl": "song URL",
      "userId": 1,
      "songImage": "song image",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
    }
    ```

- Error Response: Body validation error

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "title": "Title required for song",
        "genre": "Select a genre"
        "songUrl": "Provide song URL"
      }
    }
    ``` 


### Edit a Song

Updates and returns an existing song.

- Require Authentication: true
- Require proper authorization: Song must belong to the current user
- Request

  - Method: PUT
  - URL: /api/songs/:songId
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "title": "Walkman",
      "genere": "Hip-hop",
      "songUrl": "song URL",
      "userId": 1,
      "songImage": "song image",
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "title": "Walkman",
      "genere": "Hip-hop",
      "songUrl": "song URL",
      "userId": 1,
      "songImage": "song image",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
    }
    ```

- Error Response: Body validation error

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "title": "Title required for song",
        "genre": "Select a genre"
        "songUrl": "Provide song URL"
      }
    }
    ```

- Error response: Couldn't find a Song with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Song couldn't be found"
    }

### Delete a Song

Deletes an existing song.

- Require Authentication: true
- Require proper authorization: Song must belong to the current user
- Request

  - Method: DELETE
  - URL: /api/songs/:songId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

- Error response: Couldn't find a Song with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Song couldn't be found"
    }
    ``` 

## COMMENTS

### Get all Comments of the Current User

Returns all the comments written by the current user.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/songs/:songId/comments
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Comments": [
        {
          "id": 1,
          "userId": 2,
          "songId": 3,
          "commentBody": "This song is pure magic!",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        }
      ]
    }
    ``` 

- Error response: Couldn't find a Song with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Song couldn't be found"
    }
    ``` 

### Post a Comment for a Song based on the Song's id

Create and return a new comment for a song specified by id.

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/songs/:songId/comments
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "commentBody": "This song is pure magic!",
      "songId": 1,
      "userId" 2
    }
    ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "userId": 2,
      "songId": 1,
      "commentBody": "This song is pure magic!",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

- Error Response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "commentBody": "Comment text is required",
      }
    }
    ```

- Error response: Couldn't find a Song with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Song couldn't be found"
    }
    ```

### Edit a Comment

Update and return an existing comment.

- Require Authentication: true
- Require proper authorization: comment must belong to the current user
- Request

  - Method: PUT/PATCH
  - URL: /api/songs/:songId/comments/:commentId
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "commentBody": "Adding this to my playlist ASAP!",
      "id": 1,
      "userId": 2,
      "songId": 1,
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "userId": 2,
      "songId": 1,
      "commentBody": "Adding this to my playlist ASAP!",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-20 10:06:40"
    }
    ```

- Error Response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "commentBody": "comment text is required",
      }
    }
    ```

- Error response: Couldn't find a Comment with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Comment couldn't be found"
    }
    ``` 
### Delete a Comment

Delete an existing comment.

- Require Authentication: true
- Require proper authorization: Comment must belong to the current user
- Request

  - Method: DELETE
  - URL: /api/songs/:songId/comments/:commentId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

- Error response: Couldn't find a Comment with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Comment couldn't be found"
    }
    ``` 
## Likes

### Get all Likes for a song specified by id.

- Require Authentication: true
- Require proper authorization: login-required
- Request

  - Method: GET
  - URL: /api/likes/songs/:songId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body: none 

### Like a song specified by id.

- Require Authentication: true
- Require proper authorization: login-required
- Request

  - Method: POST
  - URL: /api/likes/songs/:songId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Song liked successfully"
    }
    ``` 


### Unlike a song specified by id.

- Require Authentication: true
- Require proper authorization: login-required
- Request

  - Method: DELETE
  - URL: /api/likes/songs/:songId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Song Unliked successfully"
    }
    ```  
## Playlists 

### Get all Playlists of the currentuser.

Returns Playlists of the currentuser.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/playlists
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Playlists": [
        {
          "id": 1,
          "title": "Playlist 1",
          "userId": 1,
          "playlistImage": "playlist image",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        }
      ]
    }
    ```  
### Add a song to a Playlist


- Require Authentication: true
- Require proper authorization: The playlist must belong to the current user
- Request

  - Method: POST
  - URL: /api/playlists/:playlistId
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "songId": 1,
      "playlistId": 2
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "songId": 1,
      "playlistId": 2,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",

    }
    ```

- Error response: Couldn't find a Playlist with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Playlist couldn't be found"
    }
    ``` 
- Error Response: Body validation error

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Bad Request", 
      "errors": {
        "songId": "This already added to the list",
      }
    }
    ```  
### Delete a Song from playlist

Deletes Song from playlist

- Require Authentication: true
- Require proper authorization: Playlist must belong to the current user
- Request

  - Method: DELETE
  - URL: /api/playlists/:playlistId/:songId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Song Successfully Removed"
    }
    ```

- Error response: Couldn't find a Song with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Song couldn't be found"
    }
    ```















