# Overall Architecture 
![](https://www.dropbox.com/s/rsi34ypelqjwjp1/architecture.png?dl=1)

# Classes
![](https://www.dropbox.com/s/171nh9ju16fe839/user_class.png?dl=1)

# Server
GET Bookshelf/{id}?JSON=true - fetches a specific bookshelf based on id<br>
POST Bookshelf/{id} - posts a JSON update from the local datastore<br>
GET Book/{id}?JSON=true - fetches a specific bookshelf based on id<br>
GET Book/{}?JSON=true- fetches all books for current user<br>

GET Student/{id}?JSON=true - fetches a user based on id<br>
POST Student/{id} - updates a user<br>

# JS Functions
GET_Books() - fetches all books for the student<br>
GET_Book(var isbn) - fetches book with specific ISBN<br>
GET_Student(var id) - fetches student profile with ID<br>
POST_Student(TBD) - sends updated student profile data to server<br>
 
UNDER CONSTRUCTION