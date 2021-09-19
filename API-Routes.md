# API-Routes
----
## users
- GET /users
- GET /users/:userId
- POST /users/:userId
- PUT /users/:userId/photo
- PUT /users/:userId
- GET /users/signup
- POST /users/signup
- GET /users/login
- POST /users/login

## posts
- GET /posts
- GET /posts/:postID
- PUT /posts/:postID
- DELETE /posts/:postID
- POST /posts/new

## comments
- GET /comments/:commentID
- GET post/:postID/comments/new
- POST post/:postID/comments/new
- PUT /comments/:commentID
- DELETE /comments/:commentID

## likes
- POST post/:postID/likes/new
- DELETE likes/:likeID