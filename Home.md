# Error Messages

## Acknowledging multiple users at once is buggy  

```python
File "/home/aurelia/.venv/local/lib/python2.7/site-packages/gevent/greenlet.py", line 534, in run
    result = self._run(*self.args, **self.kwargs)
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/socketio/server.py", line 458, in _handle_eio_message
    self._handle_event(sid, pkt.namespace, pkt.id, pkt.data)
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/socketio/server.py", line 400, in _handle_event
    r = self._trigger_event(data[0], namespace, sid, *data[1:])
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/socketio/server.py", line 426, in _trigger_event
    return self.handlers[namespace][event](*args)
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/flask_socketio/__init__.py", line 194, in _handler
    ret = handler(*args)
  File "/src/benchling/vincent_sandbox/events.py", line 48, in user_live
    emit('message', {'msg': session.get('name') + ' is currently in the room.'}, room=room)
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/flask_socketio/__init__.py", line 561, in emit
    include_self=include_self, callback=callback)
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/flask_socketio/__init__.py", line 289, in emit
    callback=kwargs.get('callback'))
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/socketio/server.py", line 183, in emit
    self.manager.emit(event, data, namespace, room, skip_sid, callback)
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/socketio/pubsub_manager.py", line 62, in emit
    'skip_sid': skip_sid, 'callback': callback})
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/socketio/kombu_manager.py", line 57, in _publish
    with self.writer_conn.SimpleQueue(self.writer_queue) as queue:
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/kombu/connection.py", line 678, in SimpleQueue
    exchange_opts, **kwargs)
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/kombu/simple.py", line 125, in __init__
    compression=compression)
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/kombu/messaging.py", line 85, in __init__
    self.revive(self._channel)
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/kombu/messaging.py", line 222, in revive
    self.declare()
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/kombu/messaging.py", line 105, in declare
    self.exchange.declare()
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/kombu/entity.py", line 174, in declare
    nowait=nowait, passive=passive,
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/amqp/channel.py", line 622, in exchange_declare
    (40, 11),  # Channel.exchange_declare_ok
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/amqp/abstract_channel.py", line 67, in wait
    self.channel_id, allowed_methods, timeout)
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/amqp/connection.py", line 241, in _wait_method
    channel, method_sig, args, content = read_timeout(timeout)
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/amqp/connection.py", line 330, in read_timeout
    return self.method_reader.read_method()
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/amqp/method_framing.py", line 189, in read_method
    raise m
ConcurrentObjectUseError: This socket is already used by another greenlet: <bound method Waiter.switch of <gevent.hub.Waiter object at 0x7f2bd9d9f640>>
<Thread at 0x7f2bd9d9caf0: <bound method Server._handle_eio_message of <socketio.server.Server object at 0x7f2bdb0a62d0>>('740a4e2ea7274217b83de35890ac6c7a', u'2/chat,["user_live",{}]')> failed with ConcurrentObjectUseError
```

## Handling disconnect event is buggy
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/gevent/pywsgi.py", line 884, in handle_one_response
    self.run_application()
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/geventwebsocket/handler.py", line 76, in run_application
    self.run_websocket()
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/geventwebsocket/handler.py", line 52, in run_websocket
    self.application(self.environ, lambda s, h, e=None: [])
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/flask/app.py", line 1836, in __call__
    return self.wsgi_app(environ, start_response)
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/flask_socketio/__init__.py", line 37, in __call__
    start_response)
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/engineio/middleware.py", line 47, in __call__
    return self.engineio_app.handle_request(environ, start_response)
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/socketio/server.py", line 308, in handle_request
    return self.eio.handle_request(environ, start_response)
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/engineio/server.py", line 231, in handle_request
    environ, start_response)
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/engineio/socket.py", line 80, in handle_get_request
    start_response)
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/engineio/socket.py", line 119, in _upgrade_websocket
    return ws(environ, start_response)
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/engineio/async_gevent.py", line 43, in __call__
    return self.app(self)
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/engineio/socket.py", line 184, in _websocket_handler
    self.close(wait=True, abort=True)
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/engineio/socket.py", line 101, in close
    self.server._trigger_event('disconnect', self.sid, async=False)
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/engineio/server.py", line 349, in _trigger_event
    return self.handlers[event](*args)
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/socketio/server.py", line 473, in _handle_eio_disconnect
    self._handle_disconnect(sid, '/')
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/socketio/server.py", line 388, in _handle_disconnect
    self._trigger_event('disconnect', n, sid)
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/socketio/server.py", line 426, in _trigger_event
    return self.handlers[namespace][event](*args)
  File "/home/aurelia/.venv/local/lib/python2.7/site-packages/flask_socketio/__init__.py", line 194, in _handler
    ret = handler(*args)
TypeError: disconnect() takes exactly 1 argument (0 given)
{'GATEWAY_INTERFACE': 'CGI/1.1',
 'HTTP_ACCEPT_ENCODING': 'gzip, deflate, sdch',
 'HTTP_ACCEPT_LANGUAGE': 'en-US,en;q=0.8',
 'HTTP_CACHE_CONTROL': 'no-cache',
 'HTTP_CONNECTION': 'Upgrade',
 'HTTP_COOKIE': 'io=ecd3978deaf04dbc843ddae7e3fcf8b6; session=eyJjc3JmX3Rva2VuIjp7IiBiIjoiT0RrMlpUVXlZekV5TnpReVpqY3dNR1F4TVRFeE9ESmhPR1EzTnpBeU5ETmtNekUzTnpGaFlRPT0ifSwibmFtZSI6InAzIiwicm9vbSI6InJvb20yIn0.CmbLgw.YBfP8EinVSXKd3L6BkE46wExiTw',
 'HTTP_HOST': 'local.bnch.us:5002',
 'HTTP_ORIGIN': 'http://local.bnch.us:5002',
 'HTTP_PRAGMA': 'no-cache',
 'HTTP_SEC_WEBSOCKET_EXTENSIONS': 'permessage-deflate; client_max_window_bits',
 'HTTP_SEC_WEBSOCKET_KEY': '1Zh3soJCoCnSKDxQU7mTdg==',
 'HTTP_SEC_WEBSOCKET_VERSION': '13',
 'HTTP_UPGRADE': 'websocket',
 'HTTP_USER_AGENT': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_11_5) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/51.0.2704.84 Safari/537.36',
 'PATH_INFO': '/socket.io/',
 'QUERY_STRING': 'EIO=3&transport=websocket&sid=ecd3978deaf04dbc843ddae7e3fcf8b6',
 'REMOTE_ADDR': '10.0.2.2',
 'REMOTE_PORT': '62137',
 'REQUEST_METHOD': 'GET',
 'SCRIPT_NAME': '',
 'SERVER_NAME': 'localhost.local',
 'SERVER_PORT': '5002',
 'SERVER_PROTOCOL': 'HTTP/1.1',
 'SERVER_SOFTWARE': 'gevent/1.1 Python/2.7',
 'flask.app': <BenchlingFlask 'benchling'>,
 'wsgi.errors': <open file '<stderr>', mode 'w' at 0x7f5f675801e0>,
 'wsgi.input': <gevent.pywsgi.Input object at 0x7f5f504887a0>,
 'wsgi.multiprocess': False,
 'wsgi.multithread': False,
 'wsgi.run_once': False,
 'wsgi.url_scheme': 'http',
 'wsgi.version': (1, 0),
 'wsgi.websocket': None,
 'wsgi.websocket_version': '13'} failed with TypeError