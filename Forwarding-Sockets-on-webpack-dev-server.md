## the FIX
`arc paste P143 | git apply`
then run
```
bin/gulp old-build-watch
bin/runworker
bin/run python manage.py run_socketio
```

## webpack-dev-server
`bin/npm install webpack-dev-server`
`bin/gulp` runs successfully, but connections are still being carried out via long-lived polling. 

## [thomasboyt](https://github.com/thomasboyt/webpack-dev-server)
`bin/npm install git+https://github.com/thomasboyt/webpack-dev-server.git`

`bin/gulp` fails to run.

```
➜  aurelia git:(socket-io-T5708) bin/gulp
[21:06:15] Using gulpfile /src/gulpfile.js
[21:06:15] Starting 'default'...
[21:06:15] Starting 'webpack-dev-server'...
[21:06:15] webpack[build-dev]  0% compile
[21:06:15] Finished 'webpack-dev-server' after 57 ms
[21:06:15] Starting 'less-dev'...
[21:06:15] [webpack:build-dev] Listening at http://0.0.0.0:5000
events.js:141
      throw er; // Unhandled 'error' event
      ^

Error: ENOENT: no such file or directory, open '/src/node_modules/webpack-dev-server/client/live.bundle.js'
  at Error (native)
```

## [mjrussell/pre-dist](https://github.com/mjrussell/webpack-dev-server/tree/pre-dist)
`bin/npm install git+https://github.com/mjrussell/webpack-dev-server.git#pre-dist`

`bin/gulp` runs successfully, but navigating to [Benchling locally](http://local.bnch.us:5000/) returns `cannot GET /`.

![Cannot GET](http://i.imgur.com/3jkB58I.png)