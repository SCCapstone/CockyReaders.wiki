personal log for 492.

Andrew J. Mitchem
19 FEB:
Decided to move away from an sql interface for the server code and stick with a simple datastore code
initial problems: none most of the code supports this
Later problems: updating books,removing books will require more framework  
beginning work on LoginHandler for the server and reworking the Bookhandler to retrieve an isbn list link to a user data module

24 FEB:
new BookHandler working for retrieving books based on user data. LoginHandler ready for linking into the app just needs the return data to be cleared up for GET and data for POST to be finalized. currently uses NoSql interface for retrieving the data. handler for adding books/purchasing books need to be designed for next beta stage.   

Server side is in working order with all the features needed for the fully functional app. design wise it still needs improvement and to be be more dynamic then it currently is. Datastore efficiency also could be improved with better querying structure/faster consistency checks

8 April:
Currently Implementing:
none global administrator accounts
server initialization page
performance issues