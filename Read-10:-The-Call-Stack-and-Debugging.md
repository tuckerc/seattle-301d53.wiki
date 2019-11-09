# Call Stack
* A call stack is a mechanism for an interpreter (like the JavaScript interpreter in a web browser) to keep track of its place in a script that calls multiple functions — what function is currently being run and what functions are called from within that function, etc.
  * When a script calls a function, the interpreter adds it to the call stack and then starts carrying out the function.
  * Any functions that are called by that function are added to the call stack further up, and run where their calls are reached.
  * When the current function is finished, the interpreter takes it off the stack and resumes execution where it left off in the last code listing.
  * If the stack takes up more space than it had assigned to it, it results in a "stack overflow" error.

# JavaScript Error Messages
* ![js error messages](https://miro.medium.com/max/2100/1*LHpmsxV3f2znpxhuAFuIqA.png)
* Light blue indicates how the error was handled
* Brownish green indicates the type of error
* Everything in red background is the call stack at the time of the error
* Types of Errors:
  * Reference errors - This is as simple as when you try to use a variable that is not yet declared
  * Syntax errors - occurs when you have something that cannot be parsed in terms of syntax
  * Range errors - Try to manipulate an object with some kind of length and give it an invalid length
  * Type errors - Like the name indicates, this types of errors show up when the types (number, string and so on) you are trying to use or access are incompatible

# Debugging
* `console.log()` is the simplest means of debugging. I often use this to print an object at the root of an error.
* Breakpoints: add a `debugger;` statement before your error to view the state of the program prior to the error. This can give insight into the nature of the problem.
* Call stack: the call stack in the image above tells you exactly where the image occurred.

# Try [TypeScript](https://www.typescriptlang.org/) if you are tired of the JavaScript loosely typed madness