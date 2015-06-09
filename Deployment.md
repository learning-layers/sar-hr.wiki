Considerations
--------------

#### HTTPS ####

**Everything should have HTTPS.** This is essential for security.

#### CORS ####

[CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Access_control_CORS) will also cause substantial problems if there are any HTTP-to-HTTPS connections (or vice versa.)

Remember to set the `CLIENT_ORIGINS` environment variable. See below for more information.

API
---

#### Requirements ####

- Ruby environment
- PostgreSQL 9.0 or newer

See the `.ruby-version` file for the currently supported version of Ruby.

#### Server ####

See `Procfile` for info on how to serve the app. Note that static files should be served separately by nginx or something similar.

In addition to normal Rails environment variables, the following variables are also accepted:

- `CLIENT_ORIGINS`

  Space-separated list of origins from which CORS requests are allowed. Set this to the URL(s) of the client application so that it can execute XHR requests.

  For example: `https://localhost https://legroup-sar.herokuapp.com`.

- `ROLLBAR_ACCESS_TOKEN`

  Token to [Rollbar](https://rollbar.com) if you want to collect exception reports.

#### Workers ####

Used for running background tasks; none at the moment.

#### Scheduled jobs ####

The following tasks should be run using Cron or something similar:

- `rake sessions:purge`

  Run at least once an hour to purge any expired sessions from the database and mark users without sessions offline.

PeerJS server
-------------

Code is at https://github.com/peers/peerjs-server.

#### Requirements ####

- Node.js environment
- Host that lets WebSocket connections through