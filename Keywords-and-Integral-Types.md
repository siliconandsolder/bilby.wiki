## Integral Types
Bilby has six integral types:
* Integer (int)
* Float (float)
* Word (word) - equivalent to a C++ std::string.
* Boolean (bool)
* Object (object) - used for instances of any class.
* Void (void) - can only be used as a return type in function/method headers

I am currently working on the following types:
* Arrays
* Characters

***
 
## Keywords
| Keyword| Operation |
| ------------- |:-------------:|
|`shout <expression>`| Prints the result of the following expression. |
|`if (<expression>)`/`else`| Equivalent to a C++ if-else statement. |
| `while (<expression>)` | Equivalent to a C++ while-loop. |
| `for (<initializer>; <conditional>; <incrementer>)` | Equivalent to a C++ for-loop. |
| `do <statement> while (<expression>)` | Equivalent to a C++ do while-loop. |
| `return <expression>` | Equivalent to a C++ return statement. Can only be used in functions/methods. |
| `me` | Used to refer to class variables/methods while inside of a class method (eg. `me.var = 5;`)|
| `<sub-class> inherits <super-class>` | Denotes the preceding class as a child of the succeeding class. |
| `super` | Similar to `me`, but instead refers to a variable/method inside of the superclass if it exists. |
| `data: <variable(s)>` | A class-only keyword that marks the beginning of all class variable declarations. |
| `method: <method(s)>` | A class-only keyword that marks the beginning of all methods. |
| `<expression> And <expression>` | A logical And operator |
| `<expression> Nand <expression>` | A logical Nand operator |
| `<expression> Or <expression>` | A logical Or operator |
| `<expression> Nor <expression>` | A logical Nor operator |
| `<expression> Not <expression>` | A logical Not operator |
| `<expression> Xor <expression>` | A logical Xor operator |
| `<expression> Xnor <expression>` | A logical Xnor operator |
| `true` | A boolean literal set to true. |
| `false` | A boolean literal set to false. |