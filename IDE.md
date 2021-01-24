This page describes the structure of the IDE.

## Electron, NodeJS or Browser
Wheel can run in three different modes: a demo version [here on github](https://arnovandervegt.github.io/wheel/site/ide/ide.html), a NodeJS version and an electron version. To allow this to work the code is separated into three layers: backend, shared and frontend.

### Backend
The backend code is the code which actually connects to an EV3 or Powered Up device.

### Shared
Some code like constant declarations and some device code is shared between the frontend and the backend.

### Frontend
The frontend code contains the presentation layer which shows up on the screen.

## Dispatcher and emitters
To decouple different components, a global dispatcher is used. 
For example, when an error occurs in the compiler, 
then [a message is dispatched](https://github.com/ArnoVanDerVegt/wheel/blob/master/js/frontend/compiler/resources/TextResource.js#L17).
The compiler has does not know anything about the console and the console does not know anything about the compiler.
The 
[console listens to messages](https://github.com/ArnoVanDerVegt/wheel/blob/master/js/frontend/ide/console/Console.js#L27) 
from the dispatcher and when a for the console a relevant message comes in then it's handled there. 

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
The base class for all dialogs is _Dialog_ which can be found in the file
[js/frontend/lib/components/Dialog.js](https://github.com/ArnoVanDerVegt/wheel/blob/master/js/frontend/lib/components/Dialog.js).

All screen components live in a layer. 
The screen layer is the first layer, where _uiId_ equals 1.
All components which can have a tab focus have a _uiId_. 

If a dialog is shown then a different _uiId_ is activated. 
A _uiId_ is pushed to a stack, the highest value on the stack is the active component layer.
All components which don't have the same _uiId_ as the popup are disabled. 
When the dialog is closed then the last _uiId_ popped from the stack and is activated again. 
All components with that uiId can receive tab focus again.
This ensures that components which are not on the active dialog can not receive tab focus.

An instance from the [UIState](https://github.com/ArnoVanDerVegt/wheel/blob/master/js/frontend/lib/UIState.js) class is passed to every component.
The component listens to an event which is triggered if the _uiId_ changes:
```javascript
this._onGlobalUIId  = ui.addEventListener('Global.UIId', this, this.onGlobalUIId);
```

The dom nodes of a dialog are only attached to the document while the dialog is visible.
Once the dialog is hidden again the dom nodes of the dialog are removed from the document.

## Frontend/backend communication
When the frontend needs information or data from the backend for example to connect to a device or retrieve a file then this is done through
a [data provider](https://github.com/ArnoVanDerVegt/wheel/blob/master/js/frontend/lib/dataprovider/dataProvider.js). 
To get a _data provider_, the _getDataProvider_ function is used. The _data provider_ is a dependency which has different implementations for electron, the browser and the demo website.

All dataproviders have a _getData_ function:

```javascript
getData: function(method, uri, params, callback) {}
```
The method can be _post_ or _get_ and the _uri_ is a path string. The `params` parameter is an object with keys/values. 
The callback will be called when the data is received and has a single `data` parameter:

```javascript
onData: function(data) {}
```

## Devices

### The frontend
For both the _EV3_ and _Powered Up_ devices the state of the device is represented in a sub class of the _BasicDeviceState_ class which is located in the 
([js/frontend/vm/BasicDeviceState.js](https://github.com/ArnoVanDerVegt/wheel/blob/master/js/frontend/vm/BasicDeviceState.js)) file.

The _EV3State_ class ([js/frontend/vm/ev3/EV3State.js](https://github.com/ArnoVanDerVegt/wheel/blob/master/js/frontend/vm/ev3/EV3State.js)) and the _Powered Up_ class ([js/frontend/vm/poweredup/PoweredUpState.js](https://github.com/ArnoVanDerVegt/wheel/blob/master/js/frontend/vm/poweredup/PoweredUpState.js)) communicate to the backend through a data provider. 
These classes do not communicate directly with the devices.
This allows the IDE to run in electron as well as in a browser.

The communication is done through an abstraction layer, a [data provider](https://github.com/ArnoVanDerVegt/wheel/wiki/IDE#frontendbackend-communication).

The [demo version](https://arnovandervegt.github.io/wheel/site/ide/ide.html) in the browser uses the web version
of the [Powered Up library](https://github.com/nathankellenicki/node-poweredup). The NodeJS version uses de same
library but it's running in a server and the data provides communicates through HTTP. 
The electron uses the library but makes direct calls.

Separate devices are represented as _layers_ with the device state class. 
The base class for a layer is _BasicLayerState_ located in the file 
[js/frontend/vm/BasicLayerState.js](https://github.com/ArnoVanDerVegt/wheel/blob/master/js/frontend/vm/BasicLayerState.js).

For _EV3_ devices, each layer represents either the primary device or for layers higher than one it represents a daisy chained device. The maximum number of _EV3_ devices is four.

For _Powered Up_ devices, each layer represents a specific device which also has to be connected separately.
The number of _Powered Up_ devices which can be connected is currently eight.

When the state of a device changes then the device class emits a signal.

NXT signals:

| Class                 | Signal                      | Description                                          |
| --------------------- | --------------------------- | ---------------------------------------------------- |
| device/nxt/LayerState | NXT.Layer*.Motor.Changed*   | A motor position changed, layer 0-3, changed 0-2.    |
| device/nxt/LayerState | NXT.Layer*.Sensor.Assigned* | A sensor type is detected, layer 0-3, assigned 0-3.  |
| device/nxt/LayerState | NXT.Layer*.Sensor.Changed*  | A sensor value is detected, layer 0-3, changed 0-3.  |

EV3 signals:

| Class                 | Signal                      | Description                                        |
| --------------------- | --------------------------- | -------------------------------------------------- |
| device/ev3/LayerState | EV3.Layer*.Motor.Assigned*  | A motor is connected, layer 0-3, assigned 0-3.     |
| device/ev3/LayerState | EV3.Layer*.Motor.Changed*   | A motor position changed, layer 0-3, changed 0-3.  |
| device/ev3/LayerState | EV3.Layer*.Sensor.Assigned* | A sensor is connected, layer 0-3, assigned 0-3.    |
| device/ev3/LayerState | EV3.Layer*.Sensor.Changed*  | A sensor value changed, layer 0-3, changed 0-3.    |

Powered Up signals:

| Class                       | Signal                      | Description                                                 |
| --------------------------- | --------------------------- | ----------------------------------------------------------- |
| device/poweredup/LayerState | PoweredUp.Layer*.Uuid       | The uuid value changed, layer 0-9.                          |
| device/poweredup/LayerState | PoweredUp.Layer*.Type       | A device is detected, layer 0-9.                            |
| device/poweredup/LayerState | PoweredUp.Layer*.Tilt       | The tilt value changed, layer 0-9.                          |
| device/poweredup/LayerState | PoweredUp.Layer*.Button     | A button value changed, layer 0-9.                          |
| device/poweredup/LayerState | PoweredUp.Layer*.Accel      | The acceleration value changed, layer 0-9.                  |
| device/poweredup/LayerState | PoweredUp.Layer*.Assigned*  | A motor or sensor is connected, layer 0-9, assigned 0-3.    |
| device/poweredup/LayerState | PoweredUp.Layer*.Changed*   | A motor or sensor value changed, layer 0-9, changed 0-3.    |

Spike signals:

| Class                   | Signal                  | Description                                               |
| ----------------------- | ----------------------- | --------------------------------------------------------- |
| device/spike/LayerState | Spike.Layer*.Gyro       | The gyro value changed, layer 0-3.                        |
| device/spike/LayerState | Spike.Layer*.Accel      | The acceleration value changed, layer 0-3.                |
| device/spike/LayerState | Spike.Layer*.Pos        | The position value changed, layer 0-3.                    |
| device/spike/LayerState | Spike.Layer*.Battery    | The battery level (0..100%), layer 0-3.                   |
| device/spike/LayerState | Spike.Layer*.Button     | The button value changed, layer 0-3.                      |
| device/spike/LayerState | Spike.Layer*.Assigned*  | A motor or sensor is connected, layer 0-9, assigned 0-3.  |
| device/spike/LayerState | Spike.Layer*.Changed*   | A motor or sensor value changed, layer 0-9, changed 0-3.  |

### The backend
The backend is accessed through a _data provider_. 
A data provider is acquired by a call to the _getDataProvider_ function declared in the file 
[js/frontend/lib/dataprovider/dataProvider.js](https://github.com/ArnoVanDerVegt/wheel/blob/master/js/frontend/lib/dataprovider/dataProvider.js).

When the electron version is active then an instance of _ElectronDataProvider_ 
([js/frontend/lib/dataprovider/ElectronDataProvider.js](https://github.com/ArnoVanDerVegt/wheel/blob/master/js/frontend/lib/dataprovider/ElectronDataProvider.js)) is returned.
If the NodeJS or browser version is active then an instance of the _HttpDataProvider_ 
([js/frontend/lib/dataprovider/HttpDataProvider.js](https://github.com/ArnoVanDerVegt/wheel/blob/master/js/frontend/lib/dataprovider/HttpDataProvider.js)) class is returned.

In the data provider there are routes which are either accessed through HTTP or called immediately.

Since the HTTP calls are asynchronous the _direct_ calls are also made asynchronous.
This is done to prevent a [leaky abstraction](https://en.wikipedia.org/wiki/Leaky_abstraction). 
By making the direct calls asynchronous it is ensured that the all implementations of the data provider behave the same way.

Because the [demo version](https://arnovandervegt.github.io/wheel/site/ide/ide.html) does not have an actual server or electron backend it uses a virtual file system which is extended by local storage for custom files.

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                                                                                     │
│ frontend/ide/simulator/SimulatorModules                                                             │
│                                                                                                     │
│ ┏━━━━━━━━━━━━━━━━━━━━━━┓ ┏━━━━━━━━━━━━━━━━━━━━━━┓ ┏━━━━━━━━━━━━━━━━━━━━━━┓ ┏━━━━━━━━━━━━━━━━━━━━━━┓ │
│ ┃     MotorModule      ┃ ┃     SensorModule     ┃ ┃    SoundModule       ┃ ┃         ...          ┃ │
│ ┗━━━━━━━━━━┯━━━━━━━━━━━┛ ┗━━━━━━━━━━┯━━━━━━━━━━━┛ ┗━━━━━━━━━━┯━━━━━━━━━━━┛ ┗━━━━━━━━━━┯━━━━━━━━━━━┛ │
│            └┈┈┈┈┈┈┈┈┈┈┈┈┬┈┈┈┈┈┈┈┈┈┈┈┴┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┴┈┈┈┈┈┈┈┈┈┈┈┈┬┈┈┈┈┈┈┈┈┈┈┈┴┈┈┈ ┈ ┈ ┈    │
│                         ┊                                                 ┊                         │
│         ┏━━━━━━━━━━━━━━━┷━━━━━━━━━━━━━━━━━┓                               ┊                         │
│         ┃  SettingsState.getActiveDevice  ┃                          Event signal                   │
│         ┗━━━━━━━━━━━━━━━┯━━━━━━━━━━━━━━━━━┛                               ┊                         │
│                         ┊                                       ┏━━━━━━━━━┷━━━━━━━━━━┓              │
│                         ┊                                       ┃  SimulatorModules  ┃              │
│                         ┊                                       ┗━━━━━━━━━┯━━━━━━━━━━┛              │
│                         ┊           ┌┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┬┈┈┈┈┈┈┈┈┈┈┈┈┴┈┈┈┈┈┈┈┈┈┈┈┬┈┈┈ ┈ ┈ ┈    │
│                         ┊┏━━━━━━━━━━┷━━━━━━━━━━━┓ ┏━━━━━━━━━━┷━━━━━━━━━━━┓ ┏━━━━━━━━━━┷━━━━━━━━━━━┓ │
│                         ┊┃      EV3Plugin       ┃ ┃    PoweredUpPlugin   ┃ ┃      SpikePlugin     ┃ │
│                         ┊┗━━━━━━━━━━━━━━━━━━━━━━┛ ┗━━━━━━━━━━━━━━━━━━━━━━┛ ┗━━━━━━━━━━━━━━━━━━━━━━┛ │
│                         ┊                                                                           │
│ frontend/vm/device/*    ┊                                                                           │
│                         ┊                                                                           │
│            ┌┈┈┈┈┈┈┈┈┈┈┈┈┴┈┈┈┈┈┈┈┈┈┈┈┬┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┬┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┐             │
│            ┊                        ┊                        ┊                        ┊             │
│ ┏━━━━━━━━━━┷━━━━━━━━━━━┓ ┏━━━━━━━━━━┷━━━━━━━━━━━┓ ┏━━━━━━━━━━┷━━━━━━━━━━━┓ ┏━━━━━━━━━━┷━━━━━━━━━━━┓ │
│ ┃       EV3State       ┃ ┃       NXTState       ┃ ┃    PoweredUpState    ┃ ┃      SpikeState      ┃ │
│ ┃   ┌────────────┐     ┃ ┃   ┌────────────┐     ┃ ┃   ┌────────────┐     ┃ ┃   ┌────────────┐     ┃ │
│ ┃   │ LayerState ├┐    ┃ ┃   │ LayerState ├┐    ┃ ┃   │ LayerState ├┐    ┃ ┃   │ LayerState ├┐    ┃ │
│ ┃   └┬───────────┘├┐   ┃ ┃   └┬───────────┘├┐   ┃ ┃   └┬───────────┘├┐   ┃ ┃   └┬───────────┘├┐   ┃ │
│ ┃    └┬───────────┘│   ┃ ┃    └┬───────────┘│   ┃ ┃    └┬───────────┘│   ┃ ┃    └┬───────────┘│   ┃ │
│ ┃     └────────────┘   ┃ ┃     └────────────┘   ┃ ┃     └────────────┘   ┃ ┃     └────────────┘   ┃ │
│ ┗━━━━━━━━━━┯━━━━━━━━━━━┛ ┗━━━━━━━━━━┯━━━━━━━━━━━┛ ┗━━━━━━━━━━┯━━━━━━━━━━━┛ ┗━━━━━━━━━━┯━━━━━━━━━━━┛ │
│            ┊                        ┊                        ┊                        ┊             │
│            └┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┴┈┈┈┈┈┈┈┈┈┈┈┈┬┈┈┈┈┈┈┈┈┈┈┈┴┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┘             │
│                                                  ┊                                                  │
│                                                  ┊                                                  │
└──────────────────────────────────────────────────┼──────────────────────────────────────────────────┘
                                                   ┊
                                    ┏━━━━━━━━━━━━━━┷━━━━━━━━━━━━━━━┓
                                    ┃     Data provider            ┃
                                    ┃     - ElectronDataProvider   ┃
                                    ┃     - HttpDataProvider       ┃
                                    ┗━━━━━━━━━━━━━━┯━━━━━━━━━━━━━━━┛
                                                   ┊
┌──────────────────────────────────────────────────┼──────────────────────────────────────────────────┐
│                                                  ┊                                                  │
│ shared/device/*                                  ┊                                                  │
│                                                  ┊                                                  │
│            ┌┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┬┈┈┈┈┈┈┈┈┈┈┈┈┴┈┈┈┈┈┈┈┈┈┈┈┬┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┐             │
│            ┊                        ┊                        ┊                        ┊             │
│ ┏━━━━━━━━━━┷━━━━━━━━━━━┓ ┏━━━━━━━━━━┷━━━━━━━━━━━┓ ┏━━━━━━━━━━┷━━━━━━━━━━━┓ ┏━━━━━━━━━━┷━━━━━━━━━━━┓ │
│ ┃         EV3          ┃ ┃         NXT          ┃ ┃      PoweredUp       ┃ ┃        Spike         ┃ │
│ ┗━━━━━━━━━━━━━━━━━━━━━━┛ ┗━━━━━━━━━━━━━━━━━━━━━━┛ ┗━━━━━━━━━━━━━━━━━━━━━━┛ ┗━━━━━━━━━━━━━━━━━━━━━━┛ │
│                                                                                                     │
└─────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

## Editors

Wheel has a number of different editors:
- [Form editor](https://github.com/ArnoVanDerVegt/wheel/blob/master/js/frontend/ide/editor/editors/form/FormEditor.js)
- [Image editor](https://github.com/ArnoVanDerVegt/wheel/blob/master/js/frontend/ide/editor/editors/image/ImageEditor.js)
- [Image viewer](https://github.com/ArnoVanDerVegt/wheel/blob/master/js/frontend/ide/editor/editors/imageviewer/ImageViewer.js)
- [Sound editor](https://github.com/ArnoVanDerVegt/wheel/blob/master/js/frontend/ide/editor/editors/sound/SoundEditor.js)
- [Wheel editor](https://github.com/ArnoVanDerVegt/wheel/blob/master/js/frontend/ide/editor/editors/text/WheelEditor.js)
- [Text editor](https://github.com/ArnoVanDerVegt/wheel/blob/master/js/frontend/ide/editor/editors/text/TextEditor.js)
- [VM Viewer](https://github.com/ArnoVanDerVegt/wheel/blob/master/js/frontend/ide/editor/editors/text/VMViewer.js)
- [LML Editor](https://github.com/ArnoVanDerVegt/wheel/blob/master/js/frontend/ide/editor/editors/text/LmsEditor.js)

The IDE has a main wrapper div which contains the editors.
Each time a file is opened a new child div with an editor is added to the main wrapper.
Only one of these editors is visible.

The base class for all editors is _Editor_ in the file
[js/frontend/ide/editor/editors/Editor.js](https://github.com/ArnoVanDerVegt/wheel/blob/master/js/frontend/ide/editor/editors/Editor.js).

The following tree shows the hierarchy of the editor classes:
```
──┬ Editor                    This class handles:
  │                             * The state of all editors
  │                             * Events to open files, close files and create files
  │
  └──┬ Editors                This class has the following:
     │                          * A wrapper div for all editors
     │                          * Code to create a new Editor sub class instance based on the file extension
     │                          * Image loader
     │                          * Sound load
     │
     ├─── home/HomeScreen     The home screen is always created but only visible if there are no editors open
    ...
     ├─── form/FormEditor     The same class can exist as multiple instances for different files
     ├─── form/FormEditor    
     └─── text/WheelEditor   

```