This page describes the structure of the IDE.

## Dispatcher and emitters
To decouple different components, a global dispatcher is used. 
For example, when an error occurs in the compiler, then a message is dispatched.
The compiler has does not know anything about the console and the console does not know anything about the compiler.
The console listens to messages from the dispatcher and when a for the console a relevant message comes in then it's handled there. 

The following code shows how a component starts listening to messages:
```javascript
dispatcher.on('Console.Log', this, this.onLog);
```
The _dispatcher.on_ function returns a function which can be called to remove the listener.

When a log message should be shown then a message can be dispatched:
```javascript
dispatcher.dispatch('Console.Log', {type: 'Info', message: 'This is an information message...'});
```

The _dispatcher_ is a special kind of _emitter_.
There are also a lot of classes which are emitters, for example the _SettingsState_ class. 
This class emits a message if a settings is changed.

## Dialogs
All screen components live in a layer. 
The screen layer is the first layer, where _uiId_ equals 1.
All components which can have a tab focus have a _uiId_. 

If a popup is shown then a different _uiId_ is activated. 
A _uiId_ is pushed to a stack, the highest value on the stack is the active component layer.
All components which don't have the same _uiId_ as the popup are disabled. 
When the popup is closed then the last _uiId_ popped from the stack and is activated again. 
All components with that uiId can receive tab focus again.
This ensures that components which are not on the active dialog can not receive tab focus.

An instance from the _UIState_ class is passed to every component.
The component listens to an event which is triggered if the _uiId_ changes:
```javascript
this._onGlobalUIId  = ui.addEventListener('Global.UIId', this, this.onGlobalUIId);
```

## Frontend/backend communication
When the frontend needs information or data from the backend for example to connect to a device or retrieve a file then this is done through
a `dataProvider`. To get a `dataProvider`, the `getDataProvider` function is used. The `dataProvider` is a dependency which has different implementations for electron, the browser and the demo website.

All dataproviders have a _getData_ function:

```javascript
getData: function(method, uri, params, callback) {}
```
The method can be _post_ or _get_ and the _uri_ is a path string. The `params` parameter is an object with keys/values. 
The callback will be called when the data is received and has a single `data` parameter:

```javascript
onData: function(data) {}
```

