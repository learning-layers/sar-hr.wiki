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

You’ll get back a new session with a token:

```json
{
  "session": {
    "token": "abcdefg1234567",
    "expires_on": "2015-07-03T13:13:43Z",
    "user": { ... }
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

#### Timing attacks ####

During authentication the email address is included as a safety measure to prevent timing attacks.

Databases don’t usually perform constant-time string comparison. If a session is searched for based on the token column, the tokens would be susceptible to timing attacks.

This is why the user is figured out first by their email, after which the associated session is searched for by the user ID. The token strings are then compared using a constant-time comparison algorithm.

This way email addresses might be susceptible to timing attacks, but at least the session details are not in danger.

Future development
------------------

- Use HTTP Basic authentication for token authentication instead of non-standard headers.
- Let the user see and invalidate their sessions.