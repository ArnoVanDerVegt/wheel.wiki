## PreProcessor
The 
[preprocessor](https://github.com/ArnoVanDerVegt/wheel/blob/master/js/frontend/compiler/preprocessor/PreProcessor.js) 
loads the source and calls the tokenizer for each file.
When a file is separated into tokens then the preprocessor parses the tokens to find and apply all meta commands. 
This can result in a number of include files, each of these include files are then loaded and parsed by the preprocessor again.

The entry point for the preprocessor is the _processFile_ function:
```javascript
preProcessor.processFile({filename: projectFilename, token: null}, 0, 0, this.filesProcessed.bind(this, 'Project name'));
```

## Tokenizer
The 
[tokenizer](https://github.com/ArnoVanDerVegt/wheel/blob/master/js/frontend/compiler/tokenizer/tokenizer.js) 
separates the loaded source into tokens. 
A token can be one or more lexemes. 
For the lexemes `for`, `if`, `while` are `keyword` tokens. 
Information about the position and file is stored with the token. 
This information can be used by the compiler for error messages and can be used by the IDE for code hints.

## Syntax validation
After all files are loaded and tokenized the syntax is validated. 
The 
[syntax validator](https://github.com/ArnoVanDerVegt/wheel/blob/master/js/frontend/compiler/syntax/SyntaxValidator.js)
checks if every lexeme is followed by a valid lexeme.

## Namespaces
If the syntax is correct then the next step is to compile a list of namespaces and apply a namespace prefix to all found namespaced identifiers.

## Compiling
The next step is compiling the tokens with a recursive descent parser. 
Boolean and math expressions are compiled to a tree structure first.
Constant expressions are optimized before the tree is converted to VM code. 
For example the expression `4 * 5` will be replaced with `20`.

## Optimization
When a command is added to the 
[program](https://github.com/ArnoVanDerVegt/wheel/blob/master/js/frontend/program/Program.js) 
it's checked against the last command(s) in the program for optimization.
For example, if the last command is: `add [10], 5` and the command which is added is: `add [10], 9`
then no new command will be added and the existing command will be changed to: `add [10], 14`.

The compilation process has two passes. 
In the first pass a database is built with a reference count, this pass does not output any code. 
The second pass generates code but only for the procedures which are actually called.
