There are three major evaluation strategies used by programming languages today:

* **Strict** or **call-by-value** evaluation, where all arguments in a function application are evaluated before the function is applied,
* **Call-by-name** evaluation, where arguments in a function application are evaluated each time they are needed in the body of the function being applied, and
* **Lazy** or **call-by-need** evaluation, where all arguments in a function application are evaluated the first time they are needed in the body of the function being applied. The result of this evaluation is memoized and used again if the argument is needed later in the function body.

The regular Source language, like most programming languages, uses strict evaluation. However, only minor changes are required in the implementation of the language to introduce lazy evaluation as discussed in section 4.2 of SICPJS. In this document, we give a brief overview of the specification of "Lazy Source," and discuss our implementation in the interpreter and transpiler of `js-slang`. We conclude with some example programs demonstrating the expressive power afforded by lazy evaluation to the programmer.