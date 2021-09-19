# Frontend Routes
----
## /
* GET / -> home page with details about our site and how to use it

## /signup -> React Modal that signs new user up

### calls to API
* GET /users/signup
* POST /users/signup


## /users/login -> React Modal that logs existing users in

### calls to API
* GET /users/login
* POST /users/login

## /explore -> explore page with details about other users' pictures

### calls to API
* GET POSTS /posts


## /users/userid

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
* POST /posts/new -> post new mission 
* PUT /users/userId -> edit user info (change photo, lat, lng, radius)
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
* PUT /posts/postID -> update your post form (you cannot change the photos, only text)
* DELETE /posts/postID -> deletes you posts


## /comments/:commentID
* GET /comments/:commentID
* GET post/:postID/comments/new
* POST post/:postID/comments/new
* PUT /comments/:commentID
* DELETE /comments/:commentID

## /likes/:likeID
* GET post/:postID/likes/new
* POST post/:postID/likes/new
* DELETE likes/:likeID






