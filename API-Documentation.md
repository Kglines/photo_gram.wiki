# API Documentation

### **All endpoints that require authentication**

***

All endpoint that require a user to be logged in.
  * **Request**: endpoints that require authentication
  * **Error Response**: Require authentication
    * **Status Code**: 401
    * **Headers**:
      * Content-Type: application/json
    * **Body**: 
      {
        "message" : "Authentication required",
        "statusCode" : 401
      }
***
### **All endpoints that require proper authorization**

***

All endpoint that require authentication and the current user does not have the correct role(s) or permission(s).
  * **Request**: endpoints that require authentication
  * **Error Response**: Require authentication
    * **Status Code**: 403
    * **Headers**:
      * Content-Type: application/json
    * **Body**: 
      {
        "message" : "Forbidden",
        "statusCode" : 403
      }

***
### Sign Up a User
***

Creates a new user, logs them in as the current user, and returns the current user's information.

  * **Require Authentication**: false
  * **Request**:
    * **Method**: POST
    * **URL**: /signup
    * **Headers**:
      * Content-Type: application/json
    * **body**:
        {
          "firstName": "Demo",
          "lastName": "Lition",
          "username": "Demo_Lition",
          "email": "Demo@aa.io",
          "password": "password",
          "bio": "A little bit about me",
          "profileImg": "me.jpg"
         }
  * **Successful Response**
    * **Status Code**: 200
    * **Headers**:
      * Content-Type: application/json
    * **Body**:
      {
        "id": 1,
        "firstName": "Demo",
        "lastName": "Lition",
        "email": "Demo@aa.io",
        "username": "Demo_lition",
        "bio": "A little bit about me",
        "profileImg": "me.jpg"
       }
  * **Error response**: User Already exists with specified email

    * **Status Code**: 400

    * **Headers**:

      * Content-Type: application/json
    * **Body**:

      {
        "message": "User already exists",
        "statusCode": 403,
        "errors": {
          "email": "User with that email already exists"
         }
       }

  * **Error response**: User already exists with the specified username

    * **Status Code**: 403

    * **Headers**:

      * Content-Type: application/json
    * **Body**:
      {
        "message": "Validation error",
        "statusCode": 400,
        "errors": {
          "email": "Invalid email",
          "username": "Username is required",
          "firstName": "First Name is required",
          "lastName": "Last Name is required"
        }
      }

***
### Log In A User
***

Logs in a current user with valid credentials and return the current user's information.
  * **Require Authentication**: false
  * **Request**
    * **Method**: POST
    * **URL**: /login
    * **Headers**:
      * Content-Type: application/json
    * **Body**:
      {
        "email": "Demo@aa.io",
        "password": "password"
      }
  * **Successful Response**
    * **Status Code**: 200
    * **Headers**:
      * Content-Type: application/json
    * **Body**:
      {
        "id": 1,
        "firstName": "Demo",
        "lastName": "Lition",
        "email": "Demo@aa.io",
        "username": "Demo_lition",
      }
  * **Error Response**: Invalid credentials

    * **Status Code**: 401

    * **Headers**:

      * Content-Type: application/json

    ***Body**:

      {
        "message": "Invalid credentials",
        "statusCode": 401
      } 
  * **Error response**: Body validation errors

    * **Status Code**: 400

    * **Headers**:

      * Content-Type: application/json
    * **Body**:

      {
        "message": "Validation error",
        "statusCode": 400,
        "errors": {
          "email": "Email is required",
          "password": "Password is required"
        }
      }

***
### **Get the Current User**
***

Returns the information about the current user that is logged in.

  * **Require Authentication**: true

  * **Request**

    * **Method**: GET
    * **URL**: /profile
    * **Body**: none
  * **Successful Response**

    * **Status Code**: 200

    * **Headers**:

      *Content-Type: application/json

    * **Body**:
      {
        "id": 1,
        "firstName": "Demo",
        "lastName": "Lition",
        "email": "Demo@aa.io",
        "username": "Demo_lition",
        "bio": "A little bit about me",
        "profileImg": "me.jpg"
        "Images": [
           {
            "id": 1,
            "userId": 1,
            "caption": "My trip to the park",
            "imageUrl": "park.jpg",
            "createdAt": "2022-11-09",
            "updatedAt": "2022-11-10",
            "num_comments": 1,
            "num_likes": 1
           }
         ]
      }
***
### **Create an Image**
***
Creates and returns a new Image
  * **Require Auth**: True
  * **Request Method**: GET
  * **URL**: /api/images
  * **Body**:
      {
        caption: "My day at the park",
        imageUrl: "park.jpg"
      }
  * **Success Response**: 201
  * **Body**:
       {
          "id": 1,
           "userId": 1,
           "caption": "My trip to the park",
           "imageUrl": "park.jpg",
           "createdAt": "2022-11-09",
           "updatedAt": "2022-11-10"
        }
  * **Errors Response**: Body Validation Error
  * **Body**:
       {
         message: "Validation Error",
         statusCode: 400,
         errors: {
           caption: "Caption is required",
           imageUrl: "Image is required"
        }
***
### **Get all Images**
***

Return all Images
  * **Require Auth**: True
  * **Request**:
    * **Method**: GET
    * **URL**: /
    * **Body**: none
  * **Success Response**
    * **Status Code**: 200
    * **Body**:
      {"Images":
        [
          {
             id: 1,
             userId: 1,
             caption: "My trip to the park",
             imageUrl: "park.jpg",
             createdAt: "2022-11-09",
             updatedAt: "2022-11-10",
             num_comments: 1,
             num_likes: 1
           },
           "User": [
             {
               "id": 1,
               "profileImg": "me.jpg",
               "username": "Demo_lition"
             }
           ],
          "Comments": [
             {
                "userId: 1,
                "body": "Nice Park"
             }
           ],
          "Likes": [
              {
                "userId": 1,
                "imageId", 1
               }
             ],
         ]
      }
***
### **Get Image by Id**
***
Returns an Image based on image ID
  * **Require Auth**: True
  * **Request**:
    * **Method**: GET
    * **URL**: /api/images/<imageId>
  * **Successful Response**: 200
  * **Body**:
    {"Images":
        [
          {
             id: 1,
             userId: 1,
             caption: "My trip to the park",
             imageUrl: "park.jpg",
             createdAt: "2022-11-09",
             updatedAt: "2022-11-10",
             num_comments: 1,
             num_likes: 1
           },
           "User": [
             {
               "id": 1,
               "profileImg": "me.jpg",
               "username": "Demo_lition"
             }
           ],
          "Comments": [
             {
                "userId: 1,
                "body": "Nice Park"
             }
           ],
          "Likes": [
              {
                "userId": 1,
                "imageId", 1
               }
             ],
         ]
      }

  * **Errors Response**: "No post with specified Id"
  * **Status Code**: 404
***
### **Edit an Image**
***
Updates the caption and returns an updated Image
  * **Require Auth**: True
  * **Request Method**: PUT
  * **URL: /images/<imageId>
  * **Body**:
        {
           caption: "Amazing!"
        }
  * **Success Response**: 200
  * **Body**:
        {
          id: 1,
          userId: 1,
          caption: "Amazing",
          imageUrl: "park.jpg",
          createdAt: "2022-11-09",
          updatedAt: "2022-11-10",
        }
  * **Error Response**: Body Validation Error
  * **Body**: 
        {
          message: "Validation Error",
          statusCode: 400,
          errors: {
             caption: "Caption is required"
           }
         }
  * **Error Response**: No Image with specified Id
  * **Body**:
       {
          message: "Image couldn't be found",
          statusCode: 404
        }
***
### **Delete an Image**
***
Deletes an existing Image
  * **Require Auth**: True
  * **Request**:
    * **Method**: GET
    * **URL**: /api/images/<imageId>
  * **Successful Response**: 200
  * **Body**:
        {
           message: "Successfully deleted",
           statusCode: 200
         }
  * **Error Response**: No Image with specified Id
  * **StatusCode**: 404
  * **Body**:
        {
           message: "Image not found",
           statusCode: 404
         }
***
### **Create a Comment based on Image Id**
***
  * **Require Auth**: True
  * **Request**:
    * **Method**: POST
    * **URL**: /api/images/<imageId>/comment
  * **Successful Response**: 200
  * **Body**:
        {
           body: "Beautiful!"
         }
  * **Successful Response**: 200
  * **Body**:
       {
          id: 1,
          imageId: 1,
          userId: 2,
          body: "Beautiful!",
          createdAt: 2022-11-11,
          updatedAt: 2022-11-11
        }
  * **Error Response**: Body Validation Errors
  * **StatusCode**: 400
  * **Body**:
        {
           message: "Validation Error",
           statusCode: 400,
           errors: {
              body: "Comment body is required"
           }
         }

***
### **Get all Comments on an Image**
***
Returns all comments on a specific image
  * **Require Auth**: True
  * **Request**:
    * **Method**: GET
    * **URL**: /api/images/<imageId>/comments
  * **Successful Response**: 200
  * **Body**:
    {
      "Comments": [
        {
           id: 1,
           userId: 1,
           imageId: 1,
           body: "Great park!",
           createdAt: "2022-11-09",
           updatedAt: "2022-11-10",
           user: {
             id: 1,
             username: "Demo_lition",
             email: "Demo@aa.io",
             firstName: "Demo",
             lastName: "Lition",
             profileImg: "me.jpg",
             bio: "A little bit about me"
          }
        ]
      }
***
### **Get details of a Comment by id**
***
Returns a single comment by id
  * **Require Auth**: True
  * **Request**:
    * **Method**: GET
    * **URL**: /api/comments/<commentId>
  * **Successful Response**: 200
  * **Body**:
    {
      id: 1,
      userId: 1,
      imageId: 1,
      body: "Great park!",
      createdAt: "2022-11-09",
      updatedAt: "2022-11-10",
      user: {
        id: 1,
        username: "Demo_lition",
        email: "Demo@aa.io",
        firstName: "Demo",
        lastName: "Lition",
        profileImg: "me.jpg",
        bio: "A little bit about me"
     },
     images: {
       id: 1,
       userId: 1,
       caption: "My trip to the park!",
       imageUrl: 'park.jpg",
       createdAt: "2022-11-09",
       updatedAt: "2022-11-10",
       num_comments: 1,
       num_likes: 1
      }
    }
***
### Edit a Comment
***
  * **Require Auth**: True
  * **Request**:
    * **Method**: PUT
    * **URL**: /api/comments/<commentId>
  * **Successful Response**: 200
  * **Body**:
     {
       body: "Edited comment"
     }
  * **Success Response**: 200
  * **Body**:
    {
       id: 1,
       userId: 1,
       body: "Edited comment",
       createdAt: "2022-11-09",
       updatedAt: "2022-11-10",
    }
  * **Error Response**: "No image with specified Id"
  * **Status Code**: 404
  * **Error Response**: "Unauthorized"
  * **Status Code**: 403
***
### **Delete a Comment**
***
Delete an existing comment
  * **Require Auth**: True
  * **Request**:
    * **Method**: DELETE
    * **URL**: /api/comments/<commentId>
  * **Successful Response**: 200
  * **Body**:
        {
          message: "Successfully Deleted",
          statusCode: 200
        }
  * **Error Response**: No Comment with specified Id
  * **Status Code**: 404
  * **Body**:
        {
           message: "Comment not found",
           statusCode: 404
        }
***
### **Create a Like based on Image Id**
***
Create and returns a new Like
  * **Require Auth**: True
  * **Request**:
    * **Method**: POST
    * **URL**: /api/images/<imagesId>/likes
  * **Successful Response**: 200
  * **Body**:
        {
           "Likes": [
              {
                 id: 1,
                 userId: 1,
                 imageId: 1
               }
             ]
          }
  * **Error Response**: No Image with specified Id
  * **Status Code**: 404
  * **Body**:
        {
           message: "Image not found",
           statusCode: 404
        }
***
### **Get All Likes**
***
Return all Likes of an Image
  * **Require Auth**: True
  * **Request**:
    * **Method**: GET
    * **URL**: /api/images/<imagesId>/likes
  * **Successful Response**: 200
  * **Body**:
        {
          "Likes": [
              {
                 id: 1,
                 userId: 1,
                 imageId: 1
               }
            ]
         }
***
### **Delete a Like**
***
Delete an existing Like
  * **Require Auth**: True
  * **Request**:
    * **Method**: DELETE
    * **URL**: /api/images/<imagesId>
  * **Successful Response**: 200
  * **Body**:
        {
           message: "Successfully deleted",
           statusCode: 200
         }
  * **Error Response**: Body validation error
  * **Status Code**: 404
  * **Body**:
        {
          message: "Like not found"
          statusCode: 404
        }
  * **Error Response**: No Image with specified Id
  * **Body**:
        {
           message: "Image not found"
           statusCode: 404
         }
***
### **Follow a User**
***
  * **Require Auth**: True
  * **Request**:
    * **Method**: POST
    * **URL**: /api/follows/users/<userId>/follow
  * **Successful Response**: 200
  * **Body**:
        {
           userId: 1
           followerId: 1
         }
  * **Successful Response**: 200
  * **Body**:
        {
          id: 1,
          userId: 1,
          followerId: 1,
          createdAt: 2022-11-10,
          updatedAt: 2022-11-11
  * **Error Response**: No User with specified Id
  * **Body**:
       {
          message: "User not found",
          statusCode: 404
        }

***
### **Get all accounts User Follows**
***
  * **Require Auth**: True
  * **Request**:
    * **Method**: GET
    * **URL**: /api/follows/users/<userId>/<followId>
  * **Successful Response**: 200
  * **Body**:
        {
           "Following": [
                {
                   userId: 1
                   followerId: 2,
                   Users: {
                      id: 1,
                      username: "Demo_lition"
                      }
                 } 
              ]
          }

***
### **Get all accounts that Follow the User**
***
  * **Require Auth**: True
  * **Request**:
    * **Method**: GET
    * **URL**: /api/follows/users/<userId>/followers
  * **Successful Response**: 200
  * **Body**:
        {
           "Followers": [
                {
                   userId: 1
                   followerId: 2,
                   Users: {
                      id: 1,
                      username: "Demo_lition"
                      }
                 } 
              ]
          }
***
### **Unfollow (delete) a User**
***
Delete a follow
* **Require Auth**: True
  * **Request**:
    * **Method**: DELETE
    * **URL**: /api/follows/users/<userId>
  * **Successful Response**: 200
  * **Body**:
        {
           message: "Successfully deleted",
           statusCode: 200
         }
  * **Error Response**: No User with specified Id
  * **Status Code**: 404
  * **Body**:
        {
           message: "User not found",
           statusCode: 404
         }
