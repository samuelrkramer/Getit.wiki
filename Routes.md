# 0: Posts 
### Front-End 
- `/posts` Collective posts page
- `/posts/new` Create posts page
   - ~*changed from `/posts/new` in order to enable stylistic decisions with NavLinks*~
- `/posts/:postId` Individual post page
- `/posts/:postId/edit` Edit posts page
### API 
- `GET /api/posts` fetches all posts
- `POST /api/posts` create new post
- `GET /api/posts/:postId` fetch single post
- `PUT /api/posts/:postId` edit a post
- `DELETE /api/posts/:postId` delete a post
# 1: Comments 
### Front-End 
- `/comments/:commendId/edit` Edit a comment
### API 
- `GET /api/posts/:postId/comments` fetch all comments on a post
- `POST /api/comments` create a new comment
- `PUT /api/comments/:id` edit a comment
- `DELETE /api/comments/:id` delete a comment
