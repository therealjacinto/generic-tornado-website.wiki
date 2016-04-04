There are a few things left for me to do in order to complete the project, but once done, this project will no longer be maintained.

### Features to incorporate
* Chat application: on the main menu page, I want to implement a chat box that uses tornado web-sockets to send messages back and forth between users and the server. 
* Finish new user page: Currently, if the user has never been logged into the website before, they are redirected to the new user page, where they can fill out additional information before creating an account (display name and first name). This will then be stored into the database.
* Remove fancy login page: Currently, the login page is not generic, and should therefore be switched to just a plain html page with no styles added.
* Remove bootstrap: If it is supposed to be generic, there is no need to have bootstrap files in the repository. Get rid of it.
* Separate classes into other files to clean up main.py
* Turn off logging
* Comment code
* Remove unused code rewrites in BaseHandler
* Modify readme so that it mimics the wiki
* Put files in proper static/templates folders
* xsrf_cookies
* rename FIBApplication to Application or app