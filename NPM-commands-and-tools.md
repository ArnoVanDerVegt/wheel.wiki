# NPM

# Starting electron
To start the electron version you can run:
```bash
$ npm start
```

# Rebuilding
To make sure that the node version works with the electron en serial port versions the rebuild command can be used.
```bash
$ npm run rebuild
```

# Testing
The test command can be used to run the unit and integration tests.
```bash
$ npm test
```

# Coverage
The run tests and check the test coverage, the cover command can be used.
After the tests are finished the coverage report can be found in the _coverage/lcov-report/index.html_ file. 
```bash
$ npm run cover
```

# Starting the server
To start the server you can run:
```bash
$ node server.js
```

# Tools
The directory _tools_ in the root of the project contains scripts to pack images, help files and JavaScripts.

## Images
The images script updates the css files and javascript files with image data.
```bash
$ node images.js
```

## Template
The template script packs all example and Wheel library files into a single javascript file.
```bash
$ node template.js
```

## Pack
The pack script packs all javascript and css files and creates new javascript and css files in the /site/ide direcory. 
```bash
$ node pack.js mini
```
