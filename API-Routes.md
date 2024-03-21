USER AUTHENTICATION/AUTHORIZATION
Sign Up - app.route('/', methods="POST')

Login - app.route('/') Invalid Credentials: Error message: "Access Denied" Status Code: 403

Delete - app.route('/', methods="DELETE')

Photos-
Users should be able to view all posted photos :
app.route('/')

Get details of a photo by id :
app.route('/int:id')

Get photos for the logged in user. :
app.route('/current')

Users should be able to create new photo :
app.route('/new/<int:user_id)', methods=["POST"])

Users should be able to update their photos :
app.route('/update/int:id', methods=["PUT"])

Users should be able to delete a photo by id :
app.route('/int:id', methods=["DELETE'])

Albums-
Logged in user should be able to view all albums :
app.route('/all')

Logged in user should be able to view details of all the photos present in an album by using album id :
app.route('/int:id')

Logged in users should be able to create new albums :
app.route("/new", methods=["GET","POST"])

Logged in users should be able to update an album by id :
app.route('/update/int:id', methods=['GET','PUT'])

Logged in users should be able to delete a photo from an album using photo id and album id :
app.route('/delete/int:albumId/int:photoId', methods=['GET','DELETE'])

Logged in user should be able to add a photo to an album :
app.route('/add/int:albumId/int:photoId', methods=['GET','POST'])

Logged in user should be able to delete an album by id :
app.route('/delete/int:id', methods=['GET','DELETE'])

Comments-
Users should be able to view all comments on a Photo :
app.route("/int:photoId", methods=["GET"])

Logged in user should be able to create new comments on a photo :
app.route("/int:photoId/postComments", methods=["POST"])

Logged in user should be able to update their comments on a photo :
app.route("/update/int:id", methods=["PUT"])

Logged in user should be able to delete their comment from a photo :
app.route("/delete/int:id", methods=["DELETE"])

Favorites-
Get all favorite photos for the logged in User :
app.route('/all')

Logged in user should be able to favorite a photo :
app.route('/int:id', methods=["POST"])

Logged in user should be able to unfavorite a photo :
app.route('/int:id', methods=["DELETE"])