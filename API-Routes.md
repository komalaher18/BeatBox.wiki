USER AUTHENTICATION/AUTHORIZATION
Sign Up - app.route('/', methods="POST')

Login - app.route('/') Invalid Credentials: Error message: "Access Denied" Status Code: 403

Delete - app.route('/', methods="DELETE')

## Songs.  
* Users should be able to view all Songs.  
app.route('/api/songs'). 

* Logged in users should be able to upload songs.  
app.route('/api/songs/upload)', methods=["POST"]). 

* Logged in users should be able to update their uploaded songs.  
app.route('/api/songs/:songId', methods=["PUT"]). 

* Logged in user should be able to delete their uploaded songs.  
app.route('/api/songs/:songId', methods=["DELETE']). 


## Comments.  
* Users should be able to view all comments on a song.  
app.route("/api/songs/:songId/comments", methods=["GET"]). 

* Logged in users should be able to create new comments on a song.  
app.route("/api/songs/:songId/postComment", methods=["POST"]). 

* Logged in users should be able to update their comment on a song. 
app.route("/api/songs/:songId/comments/:commentId", methods=["PUT"]). 

* Logged in users should be able to delete their comment from a song.  
app.route("/api/songs/:songId/comments/:commentId", methods=["DELETE"]). 


## Likes.  
* Users should be able to view the likes on a song.  
app.route("/api/likes/songs/:songId", methods=["GET"]).   

* Logged in users should be able to like a song.  
app.route("/api/likes/songs/:songId/like", methods=["POST"]).  

* Logged in users should be able to unlike a song. 
app.route("/api/likes/songs/:songId/unlike", methods=["DELETE"]).  

## Playlists.  
* Logged in should be able to view all of their playlists.  
app.route("/api/playlists", methods=["GET"]).  

* Logged in should be able to add a song to one of their playlists.  
app.route("/api/playlists/:playlistId", methods=["POST"]).  

* Logged in should be able to remove a song from a playlist.  
app.route("/api/playlists/:playlistId/:songId", methods=["DELETE"]).