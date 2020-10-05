## PreProcessor
The preprocessor loads the source and calls the tokenizer for each file.
When a file is separated into tokens then the preprocessor parses the tokens to find and apply all meta commands. 
This can result in a number of include files, each of these include files are then loaded and parsed by the preprocessor again.

## Tokenizer
The tokenizer separates the loaded source into tokens. A token can be one or more lexemes. 
For the lexemes `for`, `if`, `while` are `keyword` tokens. Information about the position and file is stored with the token. 
This information can be used by the compiler for error messages and can be used by the IDE for code hints.

## Syntax validation
After all files are loaded and tokenized the syntax is validated. The syntax validator checks if every lexeme is followed by a valid lexeme.

## Namespaces
If the syntax is correct then the next step is to compile a list of namespaces and apply a namespace prefix to all found namespaced identifiers.

## Compiling
The next step is compiling the tokens with a recursive descent parser.
