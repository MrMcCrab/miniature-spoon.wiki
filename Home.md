### About the app

This is a simple php forum created on PHP/SQL course at Laurea University of Applied Sciences. 

### Database implementation

![Database diagram](http://i.imgur.com/SlCWiJ9.png)

The database consists of three tables, users table contains data about users, threads table contains the first post of each thread, the user who started that thread and the id of the thread, messages table contains all messages. Each message can be linked to a certain thread with the thread id. 

### Design and GUI

The goal was to make the app easy to use both on mobile and on desktop. There is a slight issue with the login button on mobile devices and with very small screens, the login button clickable area is at the top edge of the button. 
Screenshots of the gui are available at [this Imgur gallery](http://imgur.com/a/PLbUR). 

### Deployment

To deploy the app on your own computer download the files and place the unzipped files in you xampp htdocs folder. In phpmyadmin create a database called forum. The apps connect script will create the needed tables. Database server connection details can be edited in connect.php if needed. Test data can be inserted with testData.sql.
