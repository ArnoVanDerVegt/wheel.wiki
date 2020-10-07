# Naming conventions

## Files and directories

### Directories
- Directory names only contain lowercase letters and numbers.

### JavaScript Files
File names use camelcase naming.
- Files which contain a class start with an uppercase
- Files which don't export a class start with a lowercase

## JavaScript

### Classes
- Classes use camelcase and start with an uppercase
```javascript
class ThisIsAnExampleClass {
}
```

### Variables
- Variables use camelCase and start with a lowercase
- If a variable is a private field in a class then it starts with an underscore
```javascript 
let myVariable = 14
class ExampleClass {
    constructor(opts) {
        this._privateField = 'Some value';    
    }
}
```

### Constants
- Constants are written uppercase with underscores
```javascript
const THIS_IS_A_CONSTANT = 1;
```

# Code style

## Javascript

### Brackets
- Brackets are used Egyptian style
```javascript
if (condition) {
    // Do something...
} else {
    // Do something else...
}
```

### Indentation
- Indentation is done with four spaces

### Comments
- Comments start with an uppercase
```javascript
// This comment starts with an uppercase...
```

### Last line
- A file should end with an empty line

