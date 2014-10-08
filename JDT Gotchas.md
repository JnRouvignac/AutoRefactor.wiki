Writing code transformations with Eclipse Java Development Tools is full of gotchas.

Here are the things to double check:
* ```IfStatement```: always check whether the else statement is null
* ```InfixExpression```: always check whether there are extendedOperands.
* ```IBinding```: always verify resolved bindings are not null