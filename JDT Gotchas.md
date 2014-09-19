Writing code transformations with Eclipse Java Development Tools is full of gotchas.

Here are the things to double check:
* ```InfixExpression```: always check whether there are extendedOperands.
* ```IBinding```: always verify resolved bindings are not null