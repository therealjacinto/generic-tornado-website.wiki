## What to install

When setting up tornado, you need to install it via pip. Also, you should install [PyJWT](https://pypi.python.org/pypi/PyJWT/1.4.0), which is used for Google Authentification. As stated on the PyJWT page, you also need to install [cryptography](https://pypi.python.org/pypi/cryptography/1.3.1).

You also need to install SQLAlchemy to setup the database to store users in. Install from via the command prompt (run as administrator) and execute `pip install SQLAlchemy`.

## What to do

You must create a OAuth 2.0 client ID on the console.developers.google.com website. Once you do this, update your settings to your new client ID (key) and client secret (secret). You must also add authorized redirect URIs to both the Client ID on google, and your settings file (for example, you can use http://localhose:8888/login).