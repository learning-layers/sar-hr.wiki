## Native app

[Browser support for WebRTC](http://iswebrtcreadyyet.com/) is still pretty bad.

Since SAR is meant to be a mobile application anyway, a native app would improve the situation dramatically.

#### Things to explore

- http://www.webrtc.org/native-code
- http://www.openwebrtc.io

## Scalability

SAR is pretty scalable!

The backend is only used for user data; all streams are peer-to-peer using WebRTC.

#### Future improvements

- **Leverage resource caching on the client side.**

  The server doesn’t need to be queried constantly since most data changes slowly.

  Frequently changing data can be propagated using notifications.

- **Use Redis pub/sub and web sockets for notifications.**

  Notifications aren’t used on the client side, but they’re implemented on the server side.

  Right now notifications work with [PostgreSQL’s LISTEN/NOTIFY](http://www.postgresql.org/docs/9.4/static/sql-notify.html) commands and [server-sent events](http://www.html5rocks.com/en/tutorials/eventsource/basics/) (long polling, basically.)

  See [`notifications_controller.rb`](https://github.com/learning-layers/sar-hr/blob/master/app/controllers/notifications_controller.rb) for more details.