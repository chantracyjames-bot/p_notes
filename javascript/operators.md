### < [Back](javascript.md)
# Operators
---
## Arithmetic
- Definition:
    - Most commonly used for mathematical operations.
- Types or arithmetic operators:
    - Addition (_+_)
        - Definition:
            - Used to add two values.
        - Example:
            ``` 
            let sum = 10 + 15; // results to 25
            ```
    - Subtraction (_-_)
        - Definition:
            - Subtracts two values from one another.
        - Example:
            ``` 
            let sum = 10 - 15; // results to -5
            ```
    - Multiplication (_\*_)
        - Definition:
            - Multiplies two values with each other.
        - Example:
            ``` 
            let sum = 10 * 15; // results to 150
            ```
    - Exponentiation (_\*\*_)
        - Definition:
            - Raises the first value to the second value.
            - An alternative for the _Math.pow(x, y)_.
        - Example:
            ``` 
            let sum = 10 ** 2; // results to 100
            ```
    - Division (_/_)
        - Definition:
            - Divides one value by the another value.
        - Example:
            ``` 
            let sum = 10 / 15; // results to 0
            ```
    - Modulus (_%_)
        - Definition:
            - Performs a division operation and returns the remainder.
        - Example:
            ``` 
            let sum = 10 % 15; // results to 5
            ```
    - Increment (_++_)
        - Definition:
            - Increases the value by one.
        - Example:
            ``` 
            let num = 10;
            num++;        // results to 11
            ```
    - Decrement (_--_)
        - Definition:
            - Decreases the value by one.
        - Example:
            ``` 
            let num = 10
            10--;        // results to 9
            ```
## Assignment
- Definition:
    - Used to assign values to variables.
- Types of assignment operators:
    - Assignment operator (_=_)
        - Definition:
            - Assigns values to variables, can also be used to initialize variables.
        - Example:
			``` 
			let myNum = 10;
			```
    - Addition assignment (_+=_)
        - Definition:
            - Used to increment (or add) a certain amount to variables.
        - Example:
			```
			let myNum = 10;
			myNum += 10; // 20
			```
    - Subtraction assignment (-=_)
        - Definition:
            - Used to decrement (or subtract) a certain amount to variables.
        - Example:
			``` 
			let myNum = 10;
			myNum -= 10; // 0
			```
    - Multiplication assignment (_\*=_)
        - Definition:
            - Used to multiply a variables by a certain amount.
        - Example:
			``` 
			let myNum = 10;
			myNum *= 10; // 100
			```
    - Exponentiation assignment (_\*=_)
        - Definition:
            - Used to raise the value by another value.
        - Example:
			``` 
			let myNum = 10;
			myNum **= 2; // 100
			```
    - Division assignment (_/\=_)
        - Definition:
            - Used to divide variables by a certain amount.
        - Example:
			``` 
			let myNum = 10;
			myNum /= 10; // 1
			```
    - Modulo assignment (_%=_)
        - Definition:
            - Used to retrieve remainder values from variables.
        - Example:
			``` 
			let myNum = 10;
			myNum %= 10; // 0
			```
    - Logical AND assignment (_&&=_)
	    - Definition:
		    - If the first value is true, the second value is assigned.
		- Example:
			```
			let myVar = true;
			let myNum = myVar &&= 10; // myNum = 10
			```
    - Logical OR assignment (_\|\|\=_)
	    - Definition:
		    - If the first value is false, the second value is assigned.
		- Example:
			```
			let myVar = true;
			let myNum = myVar ||= 10; // myNum = true
			```
    - Nullish Coalescing assignment (_??=_)
	    - Definition:
		    - If the first value is _undefined_ or _null_, the second value is assigned.
		- Example:
			```
			let myVar;
			let myNum = myVar ??= 10; // myNum = 10
			```

## Comparison
- Definition:
    - Used to compare two values logically.
    - Returns a boolean value, either a _true_ or a _false_.
- Types of comparison operators:
    - Equal To (_=\=_)
        - Definition:
            - Returns _true_ if both values are equal, _false_ otherwise.
        - Example:
            ``` 
            let a = 10;
            let b = 10;
            a == b; // true
            ```
    - Equal Value and Type (_=\=\=_)
        - Definition:
            - Returns _true_ if both values are equal and of the same data type, _false_ otherwise.
        - Example:
            ``` 
            let a = 10;
            let b = 10;
            a === b; // true
            ```
    - Not Equal To (_!\=_)
        - Definition:
            - Returns _true_ if the values are not equal, false_ _if they are equal.
        - Example:
            ``` 
            let a = 10;
            let b = 15;
            a != b; // true
            ```
    - Not Equal To (_!\=_)
        - Definition:
            - Returns _true_ if the values are not equal in value and type, false_ _if they are equal.
        - Example:
            ``` 
            let a = 10;
            let b = 15;
            a !== b; // false
            ```
    - Greater Than (_>_)
        - Definition:
            - Returns _true_ if the value to the left if greater than the value in the right.
        - Example:
            ``` 
            let a = 10;
            let b = 5;
            a > b; // true
            ```
    - Less than (_<_)
            - Returns _true_ if the value to the left if less than the value in the right.
        - Example:
            ``` 
            let a = 10;
            let b = 5;
            a < b; // false
            ```
    - Greater Than or Equal To (_>\=_)
        - Definition
            - Returns _true_ if the value to the left if greater than or equal to the value in the right.
        - Example:
            ``` 
            let a = 10;
            let b = 10;
            a >= b; // true
            ```
    - Less Than or Equal To (_<\=_)
        - Definition:
            - Returns _true_ if the value to the left if less than or equal to the value in the right.
        - Example:
            ``` 
            let a = 10;
            let b = 20;
            a <= b; // true
            ```
## Precedence
- Definition:
    - It is the order of operations, or the PEMDAS in programming.
	- Order from most important to least important:
	    - Parentheses - _()_
	    - Multiplication, Division, Modulus - _\*_, _/_, _%_
	    - Addition, Subtraction - _+_, _-_
	    - Comparison - _>_, _<_, _>\=_, _<\=_ 
	    - Equality - _=\=_, _!\=_ , _\=\=\=_, _!\=\=_
	    - Logical AND - _&&_ 
	    - Logical OR - _||_, _??_
	    - Assignment - _=_ 

- Other operators
	- _typeof_
		- Definition:
			- Returns the type of a variable or an expression.
		- Syntax:
			```
			typeof <expression>;
			```
		- Example:
			```
			typeof 100; // "number"
			```