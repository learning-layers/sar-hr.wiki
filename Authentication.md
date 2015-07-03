Sessions
--------

#### Obtaining a token ####

SAR uses token-based authentication.

Each token is tied to a session, and a user can have multiple sessions between multiple devices.

To obtain a token, issue a `POST` request to `/sessions`. You need to include the user’s email address and password as the request body:

```json
POST /sessions

{
  "user": {
    "email": "jdoe@example.com",
    "password": "hunter2"
  }
}
```

The email address is included as a safety measure to prevent timing attacks.

You’ll get back a new session with a token:

```json
{
  "session": {
    "token": "abcdefg1234567",
    "expires_on": "2015-07-03T13:13:43Z",
    "user": {
      // Representation of the associated user.
    }
  }
}
```

#### Using the token ####

The token is passed in a request header along with the user’s email address:

```
X-User-Email: jdoe@example.com
X-User-Token: abcdefg1234567
```

**Note that HTTPS is vital for this type of authentication.**

#### Session expiration ####

Sessions have an expiration timestamp set in the near future.

You don’t need to create new sessions: SAR keeps the session alive if the token is used before the session is due to expire.

If the session expires, the user needs to log in again.

Future development
------------------

- Use HTTP Basic for token authentication instead of non-standard headers.
- Let the user see and invalidate their sessions.