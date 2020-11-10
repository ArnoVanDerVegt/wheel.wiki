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

The following piece of code is from a unit test. The number n1 is assigned a value, 
the address of n1 is assigned to the pointer n. The value of n is assigned to n2, 
this involves implicit [pointer](https://en.wikipedia.org/wiki/Pointer_(computer_programming)) dereferencing. 
And in the last two lines the addr is called on n2 and the value is logged.
```
proc main()
    number ^n
    number n1, n2
    n1 = 719
    n = @n1
    n2 = n
    addr n2
    mod 0, 1
end
```
The unoptimized output of this code is:
```
0000|0000 set     [stack + 3],    719
0001|0000 set     ptr,            stack
0002|0000 add     ptr,            3
0003|0000 set     [stack + 3],    [ptr + 0]
0004|0000 set     ptr,            1
0005|0000 add     ptr,            stack
0006|0000 set     [ptr + 0],      [stack + 3]
0007|0001 set     ptr,            1
0008|0001 add     ptr,            stack
0009|0001 set     [stack + 3],    ptr
0010|0001 set     ptr,            0
0011|0001 add     ptr,            stack
0012|0001 set     [ptr + 0],      [stack + 3]
0013|0002 set     ptr,            0
0014|0002 add     ptr,            stack
0015|0002 set     ptr,            [ptr + 0]
0016|0002 set     [stack + 3],    [ptr + 0]
0017|0002 set     ptr,            2
0018|0002 add     ptr,            stack
0019|0002 set     [ptr + 0],      [stack + 3]
0020|0003 set     src,            2
0021|0003 add     src,            stack
0022|0004 mod     0,              
```
The same compiled code but optimized looks like this:
```
0000|0000 set     [stack + 1],    719
0001|0001 set     ptr,            1
0002|0001 add     ptr,            stack
0003|0001 set     [stack + 0],    ptr
0004|0002 set     ptr,            [stack + 0]
0005|0002 set     [stack + 2],    [ptr + 0]
0006|0003 set     src,            2
0007|0003 add     src,            stack
0008|0004 mod     0,              1
```
The first number of each line is the command number, the second number is a block id. 
Commands which have the same block id can be combined by the optimizer. 
Commands which have a different block id will not be combined by the optimizer because it would result in
the removal of functionally necessary code.
