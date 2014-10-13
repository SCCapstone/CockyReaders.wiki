Login Page
![](https://www.dropbox.com/s/h99e9aasrra7wkj/login_design.png?dl=1)

The login page allows user's to easily login and gain access to the actual features of the application. 
The layout of the page is pretty standard for a login page. The title at the top attracts the user's attention. There will be at least a picture of Cocky on the page. The clients wanted us to be very liberal with our use of the beloved mascot and the login page seems like an ideal spot for him. 

The first non-cosmetic element of this page is the Username entry line. Here the user, whether they are a student or a teacher will enter their username, which is derived from information gathered from the registration page linked off of this page. The Username is one of two elements required to login.

The other being the Library Card Number which functions as our password here. We will take the Username and Library Card Number and check them against values in a database. If they match the values there then the user will be logged in upon tapping the "Login" button below the entry lines. 

There is another button below the entry lines as well, the "Register" button, which simply conncets the user to our Registration page. 

A button for "Forgot Password" would be a good addition to the design of this page to allow users to still login even if they forgot their Library Card Number. This would ask the user for their Lunch PIN, which functions as a secret question would in other login systems. 
 
Registration Page
![](https://www.dropbox.com/s/8o31fi8ekjwpesx/register_design.png?dl=1)

The registration page will create new users and save them to a database to be determined later. (still need to hear back from client) The user will be routed to this page if they do not have a login already. 

In the top entry line, the user will insert their first and last name in alphabetic character form. We will parse it to get just the first and last name and save it to the database. 

The second line will Take the teachers name again just in alphabetic character form. After parsing off any Ms., Miss, Mrs., or Mr. we will save the teacher's name to the database. With this upon hearing from the client we will know if they want us to assign each individual student to certain classes/administrators through this record. 
 
The third line will require and integer amount to be input and will be saved as the primary key in the database for each user. Since no child should have the same library card number, I feel like this will be the best use for this, as well as being the user's password to get into the app. 

The fourth line will also require an integer input for the users lunch pin to be saved to the database.  This will be a backup system in the chance that the user forgets his/her library card number.

The fifth line and number selection will allow each user to select their grade. After selecting their grade it will be saved to the database for demographic reason for each grade.

Another possible addition to this page will be another input for the students school. From a dropdown menu the user can choose their school, again for demographic reasons for the administrators.

After finishing the user will click the "I'm Done" button and be rerouted to the login page, where they will login using the information provided to access the app. If the user has already been created prior to being routed to the register page they will be rerouted to a validation page, and will be able to retrieve their login information.

Bookshelf
![](https://www.dropbox.com/s/8eqdjx9eldvtjtb/bookshelf_design.png?dl=1)

The bookshelf page will be the main page the users will be interacting with, besides the books the user is reading. It will consist of several books, from which the user can choose to read, a button to log out, and a scroll bar on the right side of the page to allow the user to view all of his/her books. At the center top of the page, their will be a title that reads Student's Book Shelf, except using the student's actual name. Under each book icon will be the book's title.

Each button plays an integral part in navigating the app. The log out button will stop recording the student's information/progress and sign the user out of the app while returning the user to the log in screen.

Clicking on any of the book icons will take the user to the book's reading page. At most, the user should only be able to see 6 books at a single time. Clicking on the book's title will also take the user to the books reading page.

The scroll bar on the right hand side of the page will control what 'shelf' the user will be looking at. With the addition of the scroll bar, the user can now cycle through more books to choose from in the user's shelf. The user will not necessarily have to click the scroll bar on the right hand side of the page to scroll, but merely tapping anywhere on the page and dragging up and down, except when tapping the log out button.

Reading Page
![](https://www.dropbox.com/s/0skp7b2b5kn0h6w/book_design.png?dl=1)

The reading page is for just that: reading. The main interface for this page consists of two swipe motions, a progress bar, a menu button, and a touch-and-hold context menu.

The two swipe motions correspond to a page turn (these page turns will be animated). A swipe left turns to the next page. A swipe right turns to the previous page. Every time a page is swiped, the user's current location is updated so we can track their progress and save it. This will be saved to a local database and then uploaded to the online database if internet is available.

The progress bar will indicate how far the student has progressed in the book. It will also display the current page number below the bar. This bar (and associated page number) will disappear 5 seconds after a page turn and reappear after the next page turn or when the screen is tapped.

The "Bookshelf" button will be a button that returns the user to the bookshelf. It will also disappear 5 seconds after a page turn and reappear on the next page turn or a screen tap.

The touch and hold context menu will appear when a user selects a word. It will present the definition of the word selected. This will communicate with iOS's internal dictionary (through the dictionary API). Whenever this operation is conducted, we log the word that was looked up in the local database. When the internet is available we upload to the online database.

This interface needs to be as fluid as possible. We'll aim for no page turn animation lag for now.