> **There are development servers for tinkering that live on [Heroku](https://heroku.com).**  
>  
> Web app: <https://legroup-sar.herokuapp.com>  
> API: <https://legroup-heureka.herokuapp.com>

### Requirements ###

- Ruby environment
- PostgreSQL 9.0 or newer

See the `.ruby-version` file for the currently supported version of Ruby.

### Server ###

See `Procfile` for info on how to serve the app.

Note that static files should be served separately by nginx or something similar.

### Workers ###

None at the moment.

### Scheduled jobs ###

The following tasks should be run using Cron or something similar:

- `rake sessions:purge`

  Run at least once an hour to purge any expired sessions from the database and mark users without sessions offline.
