# Error Messages

## Acknowledging multiple users at once is buggy 

This is reproducible with users using a single connection to a port. The incidence anecdotally increases with more users. (with 2 people - 29 refreshes before error; 3 people - 3 refreshes before error)

```
# Chat log
Determining which users are currently in the room ... 
p1 is currently in the room.
p3 is currently in the room.
<p3 has disconnected.>
<p3 has entered the room.>
Determining which users are currently in the room ... 
p2 is currently in the room.
<p3 has disconnected.>
<p3 has entered the room.>
Determining which users are currently in the room ... 
p1 is currently in the room.
p2 is currently in the room.
p3 is currently in the room.
```

Following Python error appears after the p1 & p3 block and upon the refresh which produces the p2 block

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
