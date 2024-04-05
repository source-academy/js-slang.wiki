# Overview

The CSE machine is an evaluation model for Source languages, based on Chapters 3 and 4 of Structure and Interpretation of Computer Programs (SICP). It is used to evaluate programs in Source §4 Explicit-Control, as well as display the CSE Machine visualization for programs in Source §3 and Source §4.

The code that implements the CSE machine can be found in [src/cse-machine/interpreter.js](https://github.com/source-academy/js-slang/blob/master/src/cse-machine/interpreter.ts).

# Structure

The CSE machine consists of three key components:

- **Control**: A stack that stores syntax tree nodes to be evaluated and instructions to be executed. 

- **Stash**: A stack of values that is manipulated through instructions.

- **Environment**: A structure containing all bindings in the program, as well as enforcing variable scope.