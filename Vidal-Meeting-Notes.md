### April 13

Met with client. Client wants to be offline.

Can see full page and stores last read location. Location saved to server. 

Can add users (students) on webapp. Can assign new books to students.

* upload new books to server
* access books offline using localStorage
* webserver and video

### March 16

John Philips has dropped the class. Andrew and Stephen did not show.

git authors (a script I have) reports the following number of lines written by each person in the current HEAD

* 361345 author bainco
*   71 author stillsr2
*   56 author mitchem

The number of lines for stillsr2 and mitchem is too low to qualify for a passing grade in 492.

For RC1:

* save position
* use full page

### March 2

App runs on tablet.

Looking into using [skyepub](http://skyepub.net/) for displaying natively in iOS. Trying to use phonegap+skyepub. Alternatively, I think you might have to go native iOS only.

for next meeting:

* Make everything bigger.
* Try skyepub

### Feb 16

John Philips and Stephen Stills did not attend.

Some work on the backend and the interface.

For next meeting:

* User table, Reading list (users + books)
* Need to get UI, database, users, etc. integrated into one demo.
* **Integrated demo**


### Feb 2

Looking into [Appium](http://appium.io/) for testing. If not, use Selenium with web version of app.

For deployment/beta testing try [testflight](https://developer.apple.com/testflight/) or [the old way](https://developer.apple.com/library/ios/documentation/IDEs/Conceptual/AppDistributionGuide/TestingYouriOSApp/TestingYouriOSApp.html)

Issues updated.

For next meeting:

* Install and try out appium, start working on writing test.
* Demo


### Nov 10

Tiana did not attend.

Source control milestone done: team can compile and run app.

Architecture document: API (URLspace for server): List all GET /book/1.epub /books/ POST /book/2?page=33. Names of the main Javascript functions and descriptions.

TODO for next meeting:

1. Show server working
2. Maybe download epub
3. Get epub library working: showing a book
4......

### Oct 27

John did not attend.

epub and pdf, but first epub. Will use javascript epub library for display.

platform is phonegap. Team installed phonegap.

Will use appengine server. You can use www.cse.sc.edu/~username public_html to host your static files, host your .apk....

[iphone beta testing](https://developer.apple.com/library/ios/documentation/IDEs/Conceptual/AppDistributionGuide/TestingYouriOSApp/TestingYouriOSApp.html)

TODO for next meeting:

1. Pick js library, everyone install, learn.
2. Source Control Milestone: everyone push/pull/commit 


### Oct 13

Tiana did not attend.

Team is behind schedule. You need to pick a platform and start coding (to learn) ASAP. Make some decisions for the client if he is unavailable.

For the December demo you will need to have an app that runs on the ipad and can download a book from your server and show it to the user. The app should also be able to send some data back up to the server, like the fact that the user opened the book.

Design OK. Will revise again once team picks a platform. 

Client wants to use mp3 of read aloud book.

Server needs? Teacher assigns books to students.

TODO for next meeting

1. Book format? from previous mtg.
2. Need to pick platform. Everyone build Hello World app in the platform. **Important**
3. Looks like we need a server? so, Rails? google app engine? Where does the admin assign books? in the pad or the webapp? how does the admin get the data? when to upload data from the app?...answers go into Functional Reqs document.

### Sep 29

Kim Jeffcoat, Christine Shelek are contact people. They use Storia.

The app should collect data on reading: time spent, pages read, number of definitions used, etc.

Each ipad is used by many in the classroom. Push data to server.

TODO for next meeting:

1. In what format are the books stored? If you can, go for an open standard like [epub](http://en.wikipedia.org/wiki/EPUB). 
2. Does the app need to read aloud? Using a soundtrack or synthesizer?
3. Determine how you will implement the server-side. It looks like you will need a simple website plus a REST API for pushing (only?) json data. Which framework will you use? Where will the server run?
4. Can you use [phonegap](http://phonegap.com/) instead of building a native app? Given that your app will mostly just be displaying text, it makes sense. As a bonus, it would also run on Android tablets.
5. After you determine your platforms, start reading about them.

### Sept 15

John Philips missed the meeting.

The group will be meeting with the client today to figure out what the project entails, then will turn in Milestone 4.

Client requires iPad app. because they bought a bunch of ipads as part of a grant.

Group will look into Swift vs. Objective-C for development.

