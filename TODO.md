There are a few things left for me to do in order to complete the project, but once done, this project will no longer be maintained.

### Features to incorporate
* Separate classes into other files to clean up main.py
* Turn off logging
* Comment code
* Modify readme so that it mimics the wiki
* Put files in proper static/templates folders
* xsrf_cookies
* verify oauth token
* add settings.py example on wiki
* logout of google when you logout of webpage
Maybe this will work under `post(self):`

```python
auth_code = self.get_argument('code')
credentials = user.step2_exchange(auth_code)
credentials.revoke(httplib2.Http())
```

https://github.com/MatsDahlberg/phdCourse/blob/b7cf3179a43196b1841df5ec00c900fdf5ad37e1/util.py

* Verify that database only exists once for everyone and not once per individual.