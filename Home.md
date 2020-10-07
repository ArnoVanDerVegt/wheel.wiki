Welcome to the **Wheel** wiki!

In this wiki the internals of Wheel will be explained.
If you just want to use Wheel then [the wheel documentation](https://arnovandervegt.github.io/wheel/site/docs/index.html) is probably more helpful.

## Electron, NodeJS or Browser
Wheel can run in three different modes: a demo version [here on github](https://arnovandervegt.github.io/wheel/site/ide/ide.html), a NodeJS version and an electron version. To allow this to work the code is separated into three layers: backend, shared and frontend.

### Backend
The backend code is the code which actually connects to an EV3 or Powered Up device.

### Shared
Some code like constant declarations and some device code is shared between the frontend and the backend.

### Frontend
The frontend code contains the presentation layer which shows up on the screen.
