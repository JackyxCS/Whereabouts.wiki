# API-Routes

### ALL ROUTES PREPENDED WITH "/api"
----
## users
- GET /users
- GET /users/:userID
- POST /users/:userID
- PUT /users/:userId/photo
- PUT /users/:userId
- GET /users/signup
- POST /users/signup
- GET /users/login
- POST /users/login

## missions
- GET /missions/
- POST /missions/choose/
- POST /missions/
- DELETE /missions/

## posts
- GET /posts/
- GET /posts/:postID
- POST /posts/new
- PUT /posts/:postID
- DELETE /posts/:postID
- GET /posts/:postID/likes
- POST /posts/:postID/likes
- DELETE /posts/:postID/likes


## comments
- GET /comments/
- POST /comments/
- PUT /comments/:commentID
- DELETE /comments/:commentID



## likes
- GET post/:postID/likes
- POST post/:postID/likes/:likeID
- DELETE post/:postID/likes/:likeID