# API-Routes
----
## users
- GET /users/signup
- POST /users/signup
- GET /users/login
- POST /users/login
- PUT /users/username

## explore
- GET /explore

## posts
- GET /posts/:postID
- PUT /posts/:postID
- DELETE /posts/:postID
- GET /posts/new
- POST /posts/new

## comments
- GET /comments/:commentID
- GET post/:postID/comments/new
- POST post/:postID/comments/new
- PUT /comments/:commentID
- DELETE /comments/:commentID

## likes
- GET post/:postID/likes/new
- POST post/:postID/likes/new
- DELETE likes/:likeID