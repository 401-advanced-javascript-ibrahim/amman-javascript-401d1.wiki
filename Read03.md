# Async

## Javascript Runtime
- V8 one of the js runtimes that used by Chrome web browser.

## Hoisting
- The meaning of it that the variables and functions that have been declared are placed 'hosted' at the top of the code.

## The Call Stack
- This process is similar to the dirty dishes like the last dish placed got washed first, it help developers trace their errors

## The Callback Queue
- This is the place where the functions are in the waiting list, after the browser has completed its task.

## The Event Loop
- This is the guarantee that the function in the waiting list remains their until the call stack is empty, in case of empty callback queue and empty call stack.

## Javascript Callback Pattern
- Is an ability of node.js to have all asynchronous events be handled using first callbacks, this means that it is possible for libs to be written in a way will help you to handle omplex async code.

## Defining an Error First Callback
- `(err, result) => {}` , the first parameter is reserved for an error; so the value will be null or undefined if there is no error, the second callback is reserved for any successful response

## Javascript Promise Pattern (promises)
- This is a way to manage Asynchronous actions, and it easier to read since it is inline 

## File System I/O


