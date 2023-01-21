Requirements API ( backend ):

**User Login Flow**:
   * user registration is mandatory to access the application.
   * once user is registered, child account needs to be created to post about child.
   * If user forgets password, PasswordReset request needs to be submitted with user's email. Reset code will be sent to user's email and use    that code to reset the password. Reset Code is valid for 24 hours. No previous password will be allowed.  

**Authentication and Authorization**
 * Authentication and authorization is token based with JWT.
 * User can access the backend service ( expert public ones ) with Authorization token which is sent as header on successful login. Token have certain expiry time and upon expiration, user needs to request new access token with refresh token.
 * Backend services are accessible based on Roles assigned to user.

**User Posts**
 * Child account is mandatory to post anything as we are documenting about child.
 * posts can be text only, image albums and videos. Videos are yet to be developed. All posts by default will be PRIVATE ( only visible to you ). Post type needs can be changed to PUBLIC or WITHIN_NETWORK for broader visibility.
 * user can edit and delete his/her own posts. If post is deleted, it should delete all metadata associated with posts like comments, albums etc.
 * every post can be commented. Comments can be edited and deleted by the person who commented or the post owner only. When you delete comment, it should delete comment only, not the main post.
 * if a post has images, images can deleted as well or add more images to existing post. If album is created, user should be allowed to add add/delete images from that album at any given point of time.
 * user should be able to retrieve all his posts and comments / images associated with his posts.
 * user should be able to comment on each post ( main post ) and on each image associated with the post.

**Activity**
 * users activity needs to be recorded
 * activity like login, logout, post type switch from private to public ( for e.g. ) for outside visibility, password change, likes, follow etc should be recorded.

Likes, Follow, Video upload ( still left to be developed )
Brainstorm more :))





 
