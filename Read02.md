# Classes, Inheritance, Functionality
## Functional Programming

### Pure functions
- The meaning is the distinction between pure code and impure code. 
- the pure function has no side effects, can never mutate data, and can be reused.
- the impure function will return unpredictable results.

### Higher Order Function
- The functions which treated like objects are called higher order functions, like map,filter,reduce ...etc.

## Objects and Inheritance
- It's all about the prototypes of an object and how to become available once the method or the property is connected to that object, their relationship is parent and a child (prototype-based inheritance).
- Syntactic Sugar: Simplifying the syntax by using class and extends keywords

## Errors
- The main tools for debugging process is error messages, errors can be build to improve the functionality of your code.

##  Writing Good Error Messages
- Five steps to write a good error message:
  - a timestamp for errors timeline
  - a message that describe the error
  - a message that describe the reason of the error
  - a regular format for error messages allover your code

## Handling Thrown Errors
- Great way to force the developer to use the function correctly
- As sooner as your code fails, the sooner you will find and fix the bug.
- Servers and similar programs need `try {} catch (error) {}` to continue running in spite of bugs in the code.

## Error Cheat Sheet
|Type|Reason|
|----|------|
|Error|generic error|
|ReferenceError|an attempt was made to access a variable that is not defined|
|SyntaxError|the javascript is not valid|
|TypeError|a provided argument was no the allowable type|
|SystemError|a Node.js error that occurs when a system error has occurred|

## System Error Cheat Sheet
`EACCESS` - an attempt to access a file without the right permissions.

`EADDRINUSE` - an attempt to start a server on a PORT that is already in use.

`ECONNREFUSED` - a connection was deliberately refused by the target machine.

`ECONNRESET` - a connection was forcibly closed by a peer.

`EEXIST` - a file exists and the attempted action required that it didn’t.

`EISDIR`- an action expected to act on a file but found a directory.

`EMFILE` - too many files were open for your operating system to handle.

`ENOENT` - an action expected a file, but did not find one.

`ENOTDIR` - an action expected a directory, but found something else.

`ENOTEMPTY` - an action expected an empty directory, but found one with data in it.

`EPERM` - an attempt to do something that you currently don’t have permissions to do.

`EPIPE` - an attempt to write data to a connection that had been closed.

## [See it on wiki](https://github.com/401-advanced-javascript-ibrahim/amman-javascript-401d1/wiki/Read02)