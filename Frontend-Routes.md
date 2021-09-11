# Frontend Routes
----
## /
* GET / -> home page with details about our site and how to use it

## /users/signup
* GET /users/signup
* POST /users/signup

## /users/login
* GET /users/login
* POST /users/login

## /explore
* GET /explore -> explore page with details about other users' pictures

## /users/username
1. access user's coords to explore (current mission, can only see your's)
2. access user's posts
* GET /users/username -> profile page
* PUT /users/username -> edit profile form (change photo, lat, lng, radius)

## /posts/:postID
1. shows user's post images, post text, map location of post, post likes, post comments
* GET /posts/postID -> single post page
* PUT /posts/postID -> update your post form (you cannot change the photos, only text
* DELETE /posts/postID -> deletes you posts
* GET /posts/new -> get new post form
* POST /posts/new -> redirect to posts/:postID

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






