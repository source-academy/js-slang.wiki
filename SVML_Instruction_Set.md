Each instruction consists of one byte representing the instruction itself, possibly followed by more bytes that contain data, called __arguments__ below. The assembler code is a string, and assembly instructions are pairs whose head is the assembly code and whose tail is the list of arguments. Example: `list("ldf", 45, 88)` represents an `ldf` instruction whose arguments are 45 and 88.

## Misc instructions

| Assembly code | byte      | Arguments  |
| -------------  | --------- | ---------- |
| `start`        | `00`      | none       |
| `done`         | `FF`      | none       |

## Arithmetic operators

We have the following number types: g (generic, meant to be boxed), d (double), i (integer, size?)

Examples:

* `ggplus`: take two generic values from the operand stack, try to add them and push the generic result on the operand stack
* `ddplus`: take two double values from the operand stack, add them and push the double result back onto the operand stack

## Jumps

* `jof` (relative or absolute addressing?)
* `goto` (relative or absolute addressing?)

## Functions

* `ldf`
* `invoke`
* `invokeprimitive` (will we need this?)
