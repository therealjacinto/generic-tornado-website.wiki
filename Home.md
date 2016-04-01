Welcome to the tornado wiki!

This repository aims to provide a generic, login-required website back-end using the [tornado](http://www.tornadoweb.org/en/stable/) framework written in python. This repository provides a working website (with minimal effort to setup) that includes 3 webpages: login, main menu, and a new user page. 

There are a few key features I included that every private website requires:
* A login system: In this repository, login is controlled using Google Oauth2. It is setup so that the user must provide their google credentials and google will send a token to the back-end once their account has been verified. There are two reasons why authentication was done this way. First, to provide an example of how to setup Google Oauth2 in a website, and second, to avoid the need of storing passwords in the database. Which brings us to our next feature...
* A database: This back-end uses SQLAlchemy as the database toolkit. Because there are many options to use as a database, SQLAlchemy makes it easy to switch systems (PostgreSQL, MySQL, SQLite, etc.) by changing a line of code. This makes connecting the backend to an existing database much easier than if the code was committed to a particular system. The database is used to store a users google id, their email, their name, their desired display name, and the date they joined.
* Cookie creation: The login system verifies if a user is logged in or not through secure cookies. The user is not allowed to access any files or pages in the website unless they are logged in. If they are not logged in, they are redirected to login page. These cookies can also be used for websockets.

In summary, the aim of this project is to provide a generic, login-required website that provides minimal effort to setup and is geared towards people who are unfamiliar with tornado as a back-end or who want to set something up quickly.

### Note:
I have made an effort to comment all the python code in this repository. Please go through all the code so that you understand what each line does and why it is necessary. This will help you in modifying this repository to your particular needs.