## Call stack

*It is a mechanism for an interpreter to keep track of its place in a script that calls multiple functions.
* When a script calls a function, the interpreter adds it to the call stack and then starts carrying out the function.
* Any functions that are called by that function are added to the call stack further up, and run where their calls are reached.
* When the current function is finished, the interpreter takes it off the stack and resumes execution where it left off in 
  the last code listing.
* If the stack takes up more space than it had assigned to it, it results in a "stack overflow" error.

##Stack overflow

* A stack overflow occurs when there is a recursive function without an exit point. The browser has a maximum stack call that it can accomodate before throwing a stack error.

