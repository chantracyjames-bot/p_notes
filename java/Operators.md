### < [Back](java.md)
# Operators
---
## Definition:
- Operators are used to manipulate data or variables.
- Java has five main types of operators:
    1. Arithmetic
    2. Assigment
    3. Comparison
    4. Logical
    5. Precedence
## Arithmetic
- Definition:
    - The most commonly used operator for mathematical operations.
- Note:
    - To use any of the arithmetic operators, both values must be either numeric values or text values.
    - Adding a number to a string results in string concatenation.
- Types or arithmetic operators:
    - Addition (_+_)
        - Definition:
            - Used to add two values.
        - Example:
            ``` 
            int myNum = 10;
            myOtherNum = 15;
            sum = myNum + myOtherNum; // results to 25
            ```
    - Subtraction (_-_)
        - Definition:
            - Subtracts two values from one another.
        - Example:
            ``` 
            int myNum = 10;
            myOtherNum = 15;
            sum = myNum - myOtherNum; // results to -5
            ```
    - Multiplication (_\*_)
        - Definition:
            - Multiplies two values with each other.
        - Example:
            ``` 
            int myNum = 10;
            myOtherNum = 15;
            sum = myNum * myOtherNum; // results to 150
            ```
    - Division (_/_)
        - Definition:
            - Divides one value by the another value.
        - Example:
            ``` 
            int myNum = 10;
            myOtherNum = 15;
            sum = myNum / myOtherNum; // results to 0 (due to it being with two integers, not float)
            ```
    - Modulus (_%_)
        - Definition:
            - Performs a division operation and returns the remainder.
        - Example:
            ``` 
            int myNum = 10;
            myOtherNum = 15;
            sum = myNum % myOtherNum; // results to 5
            ```
    - Increment (_++_)
        - Definition:
            - Increases the value by one.
        - Example:
            ``` 
            int myNum = 10;
            ++myNum;        // results to 11 or
            myNum++;        // results to 12
            ```
    - Decrement (_--_)
        - Definition:
            - Decreases the value by one.
        - Example:
            ``` 
            int myNum = 10;
            --myNum;        // results to 9 or
            myNum--;        // results to 8
            ```

## Assigment
- Definition:
    - Used to assign values to variables.
- Types of assignment operators:
    - Assignment operator (_=_)
        - Definition:
            - Assigns values to variables, can also be used to initialize variables.
        - Example:
            ``` 
            int myNum = 10;
            ```
    - Addition assignment (_+=_)
        - Definition:
            - Used to increment (or add) a certain amount to variables.
        - Example:
            ```
            int myNum = 10;
            myNum += 10; // 20
            ```
    - Subtractiom assignment (-=_)
        - Definition:
            - Used to decrement (or subtract) a certain amount to variables.
        - Example:
            ``` 
            int myNum = 10;
            myNum -= 10; // 0
            ```
    - Multiplication assignment (_\*=_)
        - Definition:
            - Used to multiply a variables by a certain amount.
        - Example:
            ``` 
            int myNum = 10;
            myNum *= 10; // 100
            ```
    - Division assignment (_/\=_)
        - Definition:
            - Used to divide variables by a certain amount.
        - Example:
            ``` 
            int myNum = 10;
            myNum /= 10; // 1
            ```
    - Modulo assignment (_%=_)
        - Definition:
            - Used to retrieve remainder values from variables.
        - Example:
            ``` 
            int myNum = 10;
            myNum %= 10; // 0
            ```
    - Bitwise AND assignment (_&=_)
        - Definition:
            - Used for bitwise operations, using the AND logic comparisons.
        - Example:
            ``` 
            int a = 60; // 0011 1100
            int b = 13; // 0000 1101
            a &= b;     // 0000 1100 - 12 in binary
            myNum %= 10 // 0
            ```
    - Bitwise OR assignment (_|\=_)
        - Definition:
            - Used for bitwise operations, using the OR logic comparisons.
        - Example:
            ``` 
            int a = 60;  // 0011 1100
            int b = 13;  // 0000 1101
            a &= b;      // 0011 1101 - 61 in binary
            myNum %= 10; // 0
            ```
    - Bitwise XOR assignment (_^\=_)
        - Definition:
            - Used for bitwise operations, using the XOR logic comparisons
        - Example:
            ``` 
            int a = 60;  // 0011 1100
            int b = 13;  // 0000 1101
            a &= b;      // 0011 0001 - 49 in binary
            myNum %= 10; // 0
            ```
    - Left-shift assignment (_<<\=_)
        - Definition:
            - Shifts the bit to the left, effectively multipling the value by 2^n.
        - Example:
            ``` 
            int myNum = 60; // 0011 1100
            myNum <<= 2;    // 1111 0000 - 240 in binary
            ```
    - Right-shift assignment (_>>\=_)
        - Definition:
            - Shifts the bit to the right, effectively dividing the value by 2^n.
        - Example:
            ``` 
            int myNum = 60; // 0011 1100
            myNum >>= 2;    // 0000 1111 - 15 in binary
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
            int a = 10;
            int b = 10;
            a == b; // true
            ```
    - Not Equal To (_!\=_)
        - Definition:
            - Returns _true_ if the values are not equal, false_ _if they are equal.
        - Example:
            ``` 
            int a = 10;
            int b = 15;
            a != b; // true
            ```
    - Greater Than (_>_)
        - Definition:
            - Returns _true_ if the value to the left if greater than the value in the right.
        - Example:
            ``` 
            int a = 10;
            int b = 5;
            a > b; // true
            ```
    - Less than (_<_)
            - Returns _true_ if the value to the left if less than the value in the right.
        - Example:
            ``` 
            int a = 10;
            int b = 5;
            a < b; // false
            ```
    - Greater Than or Equal To (_>\=_)
        - Definition
            - Returns _true_ if the value to the left if greater than or equal to the value in the right.
        - Example:
            ``` 
            int a = 10;
            int b = 10;
            a >= b; // true
            ```
    - Less Than or Equal To (_<\=_)
        - Definition:
            - Returns _true_ if the value to the left if less than or equal to the value in the right.
        - Example:
            ``` 
            int a = 10;
            int b = 20;
            a <= b; // true
            ```

## Logical
- Definition:
    - Used to determine logic by combining one or more comparison operators, by chaining multiple conditions.
    - Based on the conditions, it returns either a _true_ or _false_, 0 or 1, respectively.
- Types of logical operators:
    - Logical AND (_&&_)
        - Definition:
            - Returns _true_ if both conditions are the _true_.
        - Example:
            ``` 
            15 > 10 && 25 < 30; // true
            ```
    - Logical OR (_||_)
        - Definition:
            - Returns _true_ if at least one condition is _true_.
        - Example:
            ``` 
            10 > 15 || 25 < 30; // true
            ```
    - Logical NOT (_!_)
        - Definition:
            - Negates (or flips) the logical value, i.e. _true_ becomes _false_, vice versa.
        - Example:
            ``` 
            !(15 > 10 && 25 < 30); // false
            ```

## Precedence
- Definition:
    - It is the order of operations, or the PEMDAS in programming.
	- Order from most important to least important:
	    - Parentheses - _()_
	    - Multiplication, Division, Modulus - _\*_, _/_, _%_
	    - Addition, Subtraction - _+_, _-_
	    - Comparison - _>_, _<_, _>\=_, _<\=_ 
	    - Equality - _=\=_, _!\=_ 
	    - Logical AND - _&&_ 
	    - Logical OR - _||_
	    - Assignment - _=_ 

## Other Operators
- Ternary operator
    - Definition:
        - A Ternary operator is like an on the fly version of an _if_-_else_ statement.
        - Mainly used to determine the value of a varible without declaring an _if_-_else_ statement.
    - Syntax:
        ```
        <condition> ? <expressionIfTrue> : <expressionIfFalse>;
        ```
    - Example:
        ```
        boolean idkman = (1 == 1) ? true : false;
        ```
- Nested ternaries 
    - Definition:
        - An operator that acts like a _if_-_else if_-_else_ statement.
    - Syntax:
        ```
        <condition> ? <expressionIfTrue> : <condition> ? <expressionIfTrue> : <expressionIfFalse>;
        ```
    - Example:
        ```
        double lumbago = (1 < 2) ? 2.13 : (3 < 2) ? 2.43 : 3.14;
        ```