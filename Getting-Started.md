## What to install

After installing python 3.X, install [tornado](https://pypi.python.org/pypi/tornado/4.3) by opening the command prompt as administrator and executing `pip install tornado`. 

Next, install [PyJWT](https://pypi.python.org/pypi/PyJWT/1.4.0), by executing `pip install PyJWT'. PyJWT is used for Google Authentification. As stated on the PyJWT page, you also need to install [cryptography](https://pypi.python.org/pypi/cryptography/1.3.1) by executing `pip install cyrptography`.

For databasing, we use SQLAlchemy. Install by executing `pip install SQLAlchemy`.

## What to do

You must create a OAuth 2.0 client ID on the console.developers.google.com website. Once you do this, update your settings to your new client ID (key) and client secret (secret). You must also add authorized redirect URIs to both the Client ID on google, and your settings file (for example, you can use http://localhose:8888/login).