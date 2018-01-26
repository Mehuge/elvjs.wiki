Documentation
=============

### `var elvjs = require('elvjs')
Access the elvjs API.  This includes the following:

### `elvjs.EventEmitter`
### `var EventEmitter = require('elvjs').EventEmitter`
Get the event emitter constructor.  This can be used to create custom event emitters, as follows:
```JavaScript
var myEmitter = new EventEmitter()
```

### `elvjs.events`
### `var events = require('elvjs').events`
Get the global event emitter.  This is just a global instance of `EventEmitter` created at module load time.

### `events.addListener(name, once, handler)`
### `events.on(name, handler)`
### `events.once(name, handler)`
### `events.listenOnce(name, handler)`
Register a handler for a named event using the global events emitter, and return a handle to the event, which should be used in a call to `events.removeListener`. `on` is an alias for `addListener`. If `once` is used, or is passed as `true` to `addListener` then the handler is automatically removed after it had been triggered once.

### `events.removeListener(handle)`
### `events.off(handle)`
Remove a previously registered event handler.  The `handle` is the value returned from a previous call to `events.addListener`.  `off` is an alias for `removeListener`.

### `events.fire(name, arg, ...)`
### `events.emit(name, arg, ...)`

**Examples**

```JavaScript
// Global Event Emitter Example
var events = require('elvjs').events;
var h = events.on('my-event', console.log);
events.fire('my-event', 'anything I like');
events.fire('my-event', { a: 1, b: 2 }, { c: 3 }, 4, 'multiple arguments');
events.off(handler);
```

```JavaScript
// Custom Event Emitter Example
var EventEmitter = require('elvjs').EventEmitter;
var custom = new EventEmitter()
var h = custom.on('my-event', console.log);
custom.fire('my-event', 'anything I like');
custom.fire('my-event', { a: 1, b: 2 }, { c: 3 }, 4, 'multiple arguments');
custom.off(handler);
```

