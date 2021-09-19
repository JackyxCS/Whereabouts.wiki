# Frontend Routes
----
## / (HOME PAGE) -> home page with details about our site and how to use it

## /signup -> REACT MODAL that signs new user up

### calls to API
* GET /users/signup
* POST /users/signup


## /users/login -> REACT MODAL that logs existing users in

### calls to API
* GET /users/login
* POST /users/login

## /explore -> explore page with details about other users' pictures

### calls to API
* GET POSTS /posts


## /users/userid (PROFILE PAGE)

1. access user's coords to explore (current mission, can only see your's)
2. access user's posts
3. user can update user coordinates  
4. user create posts to missions that they currently are on
5. user can accept one of three missions
6. user can update profile picture

### calls to API
* GET /users/ -> profile page
* GET /posts/-> redux filters session users posts
* GET /posts/new -> get new post form
* POST /posts/new -> REACT MODAL post new mission 
* PUT /users/userId -> edit user info (lat, lng, radius)
* PUT /users/userId/photo -> edit user profile picture
* GET /missions/ -> gets 3 random missions
* POST /missions/choose/ -> used for accepting ONE mission
* POST /missions/ -> post of accepted mission to database
* DELETE /missions/ -> deletes mission 


## /posts/:postID

1. shows user's post images, post text , and time posted 
2. shows user's map location of post
3. shows user's post likes
4. shows user's post comments
5. logged in user's can edit the description to their own posts 
6. logged in user's can delete their own posts
7. logged in user's can make comments
8. logged in user's can edit their own comments
9. logged in user's can delete their own  comments
10. logged in users can like posts
11. logged in users can unlike posts


### calls to API
* GET /posts/postID -> single post page
* PUT /posts/postID -> REACT MODAL update post description form
* DELETE /posts/postID -> deletes user post

* GET /comments/ -> gets all comments, specific post comments filtered
* GET post/:postID/comments/new -> REACT MODAL get comment submission form 
* POST post/:postID/comments/new -> post new comment
* PUT /comments/:commentID -> edit a specific users comment
* DELETE /comments/:commentID  -> delete a specific users comment

## likes 
likes were housed in post_user_like_ids array that was returned from post routes to.dict() method

GET /posts/:postId -> get post likes on post_user_like_ids key
PUT /post/:postId -> add or delete likes on post_user_like_ids key 







