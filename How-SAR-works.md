Where is it?
------------

The prototype is served from these endpoints:

Server            | URL
----------------- | -------------------------------------
Web app           | https://legroup-sar.herokuapp.com
API               | https://legroup-heureka.herokuapp.com
Connection broker | https://legroup-p2p.herokuapp.com

How do I use it?
----------------

- You’ll need the latest Chrome on your computer or on Android.
- Works on HTTPS only.
- Doesn’t work behind or across strict firewalls.

Android’s WebRTC support is finicky. When connected, you need to switch camera views to get them both to stream by tapping the thumbnail at the top of the screen twice. No idea why this doesn’t work properly.

Front-end
---------

A pretty small AngularJS-based [client-side web application](https://github.com/learning-layers/sar-hr-front).

Uses a couple of libraries to provide core functionality:

- [PeerJS](http://peerjs.com/) for WebRTC
- [Paper.js](http://paperjs.org/) for drawing

Back-end
--------

SAR is served using a few back-end services.

- **Web server**

  Serves the [client-side web application](https://github.com/learning-layers/sar-hr-front). It can be nginx, Apache or something else entirely.

  For the prototype, the web app is served by Heroku using just a simple Rack server. It’s easy to deploy to and has HTTPS, but it’s not that fast. It doesn’t really matter for the prototype.

- **API**

  Serves the Rails-based API that has information about users and their skills.

  Knows peer IDs so that calls can be connected to the right users using WebRTC. Provides real-time status notifications (not used on the client side yet.)

  Requires a PostgreSQL database and a task runner (e.g. Cron.) Runs on Heroku for the prototype; database and scheduled tasks are provided by plugins.

  See [Deployment](https://github.com/learning-layers/sar-hr/wiki/Deployment) for more details.

- **Connection broker**

  A Node.js-based [PeerJS server](https://github.com/peers/peerjs-server) is used for brokering connections between users.

  Since we’re using HTTPS, we need to host our own instance. Nothing special about it, runs fine with the default configuration.

  Surprise! It runs on Heroku.