The authentication server is best accessed at <https://platypuss.net>, although the beta site will usually also work. Besides serving the Platypuss website it's also responsible for keeping track of accounts and authentication across the service. It stores the email address, username and about-me for each account on the platform, as well as a hash of the password (the password itself never leaves the client in plain text form). This page will outline the various URLs you can access on the website to do certain things.

## Logging In

### `/login`

Creating an account and signing in is handled by way of an HTTP POST request to <https://platypuss.net/login>, with the body of the request a JSON representation of an object with these properties:

- `createNew`: boolean, false if we're logging into an existing account, true if we're trying to create a new one.
- `email`: string, the email address of the account if logging in and the address to send a verification email to if creating a new one.
- `password`: string, the password hashed in a method outlined below.
- `server`: string, deprecated, defaults to `"example.com"`.

The server will respond with a JSON object, containing some fields:

- `alreadyExists`: boolean, true if an account with that email address existed before the request was sent, false otherwise.
- `passwordMatches`: boolean, undefined if `createNew` was true as there's no password to compare it against, otherwise true if the password was correct and false if it was incorrect.
- `sessionID`: string, a session token that can be used for other authentication-related requests.