# Users
Unregistered users can signup for an account
* POST /signup

Registered users can login
* POST /login

Logged in users can logout
* POST /logout

# Posts
Users can create, view, edit, and delete posts
* GET /api/posts
* POST /api/posts
* PUT /api/posts/:post_id
* DELETE /api/posts/:post_id

# Comments
Users can create, view, edit, and delete comments

* GET /api/comments/
* POST /api/comments/
* PUT /api/comments/comment_id
* DELETE /api/comments/comment_id

# Post Likes and Comment Likes
Users can like and unlike posts as well as comments

* POST /api/posts/:post_id/like
* POST /api/comments/:comment_id/like
