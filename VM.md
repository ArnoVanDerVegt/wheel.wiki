# Commands
The virtual machine has 16 commands. 
Each command can have up to two parameters.

|  # | Command | Description                                                 |
| -- | ------- | ----------------------------------------------------------- |
|  0 | call    | Call a procedure                                            |
|  1 | ret     | Return from a procedure                                     |
|  2 | copy    | Copy from the source register to the destination register.  |
|  3 | jmpc    | Jump conditional, based on the given flag value.            |
|  4 | mod     | Call a module.                                              |
|  5 | set     | Set a value.                                                |
|  6 | add     | Add a value.                                                |
|  7 | sub     | Subtract a value.                                           |
|  8 | mul     | Multiply a value.                                           |
|  9 | div     | Divide a value.                                             |
| 10 | and     | Logic and a value.                                          |
| 11 | or      | Logic or a value.                                           |
| 12 | cmp     | Compare two values.                                         |
| 13 | setf    | Set a flag.                                                 |
| 14 | sets    | Set a string.                                               |
| 15 | adds    | Add a string.                                               |

## call command
The call command has two parameters. The first parameter is the offset in the code, the second is the current stack usage.
When a call is made then the value of the _stack_ register and the _code_ register values are saved on the stack.
```
call offset, stack
```

## ret command
The ret command has a single parameter, the value of the parameter is stored in the _ret_ register.

Some module calls, for example the _round_ function in the _math_ module set the _ret_ register. 
Modules can set a _keepRet_ value which has the effect that the parameter of the _ret_ command is ignored after that module call is made.
```
ret 0
```

## copy command
The copy command has two parameters but the first one is ignored. 
The second parameter is the number of values which have to be copies.
The copy command copies from the address set in the _src_ register to the address set in the _dest_ register.
```
copy 0, 10
```

There are four parameter types:

| Type     | Value |
| -------- | :---: |
| Constant | 0     |
| Global   | 1     |
| Local    | 2     |
| Pointer  | 3     |

The combination of a command and two parameters can be stored in eight bits:

| Bits:    | 8..5    | 4..3             | 2..1              |
| :------: | :-----: | :--------------: | :---------------: |
| Function | Command | First param type | Second param type |

# Registers

| Register | Offset | Function
| -------- | :----: | ------------------------------------------------------------------- |
| stack    | 0      | The stack pointer, used to address local variables.                 |
| src      | 1      | The source register used to pass data to modules and to copy data.  |
| dest     | 2      | The destination register, used to copy data.                        |
| ptr      | 3      | The pointer register, used to address variables.                    |
| code     | 4      | The code offset.                                                    |
| return   | 5      | The return value.                                                   |
| flags    | 6      | The flags to store the result of a comparison.                      |
| range1   | 7      | The first range check register.                                     |
| range2   | 8      | The second range check register.                                    |

# Flags

When two values are compared then the first six bits of the flags register will be given a value based on the following conditions:

| Flag | Bit # | Value | Description      |
| ---- | ----- | ----- | ---------------- |
| eq   | 1     | 1     | Equal            |
| neq  | 2     | 2     | Not equal        |
| l    | 3     | 4     | Less             |
| le   | 4     | 8     | Less or equal    |
| g    | 5     | 16    | Greater          |
| ge   | 6     | 32    | Greater or equal |
