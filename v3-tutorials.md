This is a draft of some of the beginner tutorials I'll put in the coming manual.

## Providers

To create a service, use `core.make('service-name', ...args)`.

This is the service provider interface:

```javascript
class ServiceProvider {
  constructor(core) { this.core = core; }
  async init() {} // Register your services here
  start() {} // Anything you want to do after successfully booting
  destroy() {}
}
```

### Register: Factory

To register a factory:

```javascript
core.instance('service-name', (...args) => new SomeClass(...args));
```

### Register: Singletons

To register a singleton:

```javascript
core.singleton('service-name', () => new SomeClass({foo: 'bar'}));
```

### Usage

To add a service provider, add this to your main entry point (by default `src/client/index.js`):

```javascript
import {SomeServiceProvider} from 'somewhere';
// ...
const init = () => {
  // ...
  osjs.register(SomeServiceProvider);
  // ...
};
// ...
```

## Applications

You can use the [official example package](https://github.com/os-js/osjs-example-package) as a bolilerplate for your project.

To create a new `Application` instance:

```javascript
const proc = core.make('osjs/application', {
  args: {}, // Launch arguments (argv)
  options: {}, // Launch options
  metadata: {} // A JSON that describes what package this application belongs to
});
```

### Events

* `destroy => ()`
* `create-window => (win, proc)`
* `destroy-window => (win, proc)`

### HTTP Requests

You can make HTTP requests to the server using `proc.request(path)`. By default the endpoints are `/packages/{name}/{path}` and the routes are defined in your applications server script.

```javascript
app.post(route, cb); // or get(), any(), etc. (Express)
```

### WebSockets

You can also create WebSocket connections with the `proc.socket()` method. By default the endpoint is `/packages/{name}/{path}` and the bindings are defined in your applications server script:

```javascript
app.ws(route, cb) // (Express+WS)
```

## Windows

To create a new `Window` instance:

```javascript
// Attach to the application
const win = proc.createWindow()

// Outside your application
const win = core.make('osjs/window')
```

If you want to close your application when the window is destructed simply handle the event:

```javascript
win.on('destroy', () => proc.destroy());
```

### Render window

Use the provided render method to put content into your Window:

```javascript
win.render($content => $content.appendChild(
  document.createTextNode('Hello World!')
));
```

### Events

* `moved => (position, win)` - After movement completes
* `resized => (dimension, win)` - After resize completes
* `destroy => ()` - Destroyed
* `init => (win)` - On init
* `render => (win)` - On render
* `close => (win)` - On close
* `focus => (win)` - On focus
* `blur => (win)` - On blur
* `minimize => (win)` - On minimize
* `maximize => (win)` - On maximize
* `raise => (win)` - On "un-minimize"
* `restore => (win)` On "un-maximize"

### Media Queries

You can assign local media queries to a window using attributes. By default OS.js provides:

* `small:<=640px`
* `medium:<=1024px`
* `large:>=1024px`

```javascript
.createWindow({
  attributes: {
    mediaQueries: {
      custom: 'screen and (min-width: 1280px)'
    }
  }
})
```

The `mediaQueries` key will be assigned to a `data-media=""` attribute on your Window root DOM element so you can create responsive interfaces via CSS. You can also get the media state via `win.state.media`.

## Bus-es

To create your own bus (event handler/event dispatcher) use the provided service:

```javascript
const bus = core.make('osjs/event-handler');
bus.on('greet', (who) => console.log(`Hello ${who}!`));
bus.emit('greeet', 'world');
```

## GUI

OS.js uses Hyperapp for its GUI components by default.

A basic example on usage:

```javascript
import {h, app} from 'hyperapp';

const createView = (state, actions) => h('div', {}, [
  h('div', {}, String(state.counter)),
  h('button', {type: 'button', onclick: () => actions.increment()}, 'Increment counter'})
]);

const createApp = (proc, win, $content) => {
  app({
    counter: 0
  }, {
    increment: () => state => {counter: state.counter + 1}
  }, createView, $content);
};

// ...
win.render($content => createApp(proc, win, $content));
// ...
```

And to use OS.js components, simply import and apply:

```javascript
import {Button} from '@osjs/gui';

const createView = (state, actions) => h('div', {}, [
  h('div', {}, String(state.counter)),
  h(Button, {onclick: () => actions.increment(), label: 'Increment counter'})
]);
```

## Notifications

You can spawn a notification using:

```javascript
core.make('osjs/notification', {message: 'Hello World'})
```

## Dialogs

To create a dialog use the provided service:

```javascript
// name: dialog name (alert, confirm, prompt, color, font, file, progress)
// args: an object with arguments for given dialog
core.make('osjs/dialog', name, args, (btn, value) => {
  // btn: which button was pressed (ex: ok, yes, no, cancel)
  // value: the value of the dialog
});
```

The default Dialog Service provider allows you to add (or override) dialogs:

```javascript
import {Dialog} from '@osjs/dialogs';
class MyDialog extends Dialog {}

osjs.register(DialogServiceProvider, {
  args: {
    registry: {
      'my-dialog': MyDialog
    }
  }
});
```

## Panel Items

The default Panel Service provider allows you to add (or override) panel items:

```javascript
import {PanelItem} from '@osjs/panels';
class MyPanelItem extends PanelItem {}

osjs.register(PanelServiceProvider, {
  args: {
    registry: {
      'my-panel-item': MyPanelItem
    }
  }
});
```