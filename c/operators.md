### < [Back](c.md)
# Operators
---
- Definition:
	- Used to manipulate data or variables.
	- C has five main types of operators.
- Arithmetic Operators
	- Definition:
		- Commonly used for mathematical operations
	- Addition (+)
		- Definition:
			- Used to add two values if and only if they are of the similar data type.
		- Example:
			```
			10 + 15 // results to 25
			```
	- Subtraction (-)
		- Definition:
			- Subtracts two values from one another
		- Example:
			```
			10 - 15 // results to -5
			```
	- Multiplication (\*)
		- Definition:
			- Multiplies two values with each other
		- Example
			```
			10 * 15 // results to 150
			```
	- Division (/)
		- Definition:
			- Divides one value by the other
		- Example:
			```
			10 / 15 // results to 0 (due to it being with two integers, not float)
			```
	- Modulus (%)
		- Definition:
			- Returns the division remainder.
		- Example:
			```
			10 % 15 // results to 5
			```
	- Increment (++)
		- Definition:
			- Raises the value by one.
		- Example:
			```
			++10 // 11 
			// or
			10++ // 11
			```
	- Decrement (--)
		- Definition:
			- Lowers the value by one.
		- Example:
			```
			--10 // 9 
			// or
			10-- // 8
			```  
- Assignment Operators
	- Definition:
		- Used to assign values to variables
	- Assignment operator (=)
		- Definition:
			- Used to assign any values to variables, mainly to initialize or reinitialize variables.
		- Example:
			```
			int 10 = 10;
			```
	- Addition assignment (+=)
		- Definition:
			- Used to increment (or add) values
		- Example:
			```
			int my_num = 10;
			my_num += 10; // 20
			```
	- Subtraction assignment (-=)
		- Definition:
			- Used to decrement (or subtract) values.
		- Example:
			```
			int 10 = 10;
			10 -= 10; // 0
			```
	- Multiplication assignment (*=)
		- Definition:
			- Used to multiply values.
		- Example:
			```
			int 10 = 10;
			10 *= 10; // 100
			```
	- Division assignment (/=)
		- Definition:			
			- Used to divide values.
		- Example:
			```
			int 10 = 10;
			10 /= 10; // 1
			```
	- Modulo assignment (%=)
		- Definition:
			- Used to retrieve remainder values
		- Example:
			```
			int 10 = 10;
			10 %= 10; // 0
			```
	- Bitwise AND assignment (&=)
		- Definition:
			- Used for bitwise operations, uses the AND logic comparisons.
		- Example:
			```
			int a = 60; // 0011 1100
			int b = 13; // 0000 1101
			a &= b; // 0000 1100 - 12 in binary
			10 %= 10 // 0
			```
	- Bitwise OR assignment (|=)
		- Definition:
			- Used for bitwise operations, uses the OR logic comparisons.
		- Example:
			```
			int a = 60; // 0011 1100
			int b = 13; // 0000 1101
			a &= b; // 0011 1101 - 61 in binary
			10 %= 10 // 0
			```
	- Bitwise XOR assignment (^=)
		- Definition:
			- Used for bitwise operations, uses the XOR logic comparisons.
		- Example:
			```
			int a = 60; // 0011 1100
			int b = 13; // 0000 1101
			a &= b; // 0011 0001 - 49 in binary
			10 %= 10 // 0
			```
	- Left-shift assignment (<<=)
		- Definition:
			- Shifts the bit to the left, effectively multiplies the value by 2^n.
		- Example:
			```
			int 10 = 60; // 0011 1100
			10 <<= 2; // 1111 0000 - 240 in binary
			```
	- Right-shift assignment (>>=)
		- Definition:
			- Shifts the bit to the right, effectively divides the value by 2^n.
		- Example:
			```
			int 10 = 60; // 0011 1100
			10 >>= 2; // 0000 1111 - 15 in binary
			```

- Comparison
	- Definition:
		- Used to compare two values, returns a Boolean that is either true or false.
	- Equal to (\=\=)
		- Definition:
			- Returns true if both values are equal, false otherwise.
		- Example:
		```
		int a = 10;
		
		int b = 10;
		
		a == b; // true
		```
	- Not equal to (\!\=)
		- Definition:
			- Returns true if the values are not equal, false if they are equal.
		- Example:
			```
			int a = 10;
			
			int b = 15;
			
			a != b; // true
			```
	- Greater than (>)
		- Definition:
			- Returns true if the value to the left if greater than the value in the right.
		- Example:
			```
			int a = 10;
			int b = 5;
			a > b; // true
			```
	- Less than (<)
		- Definition:
			- Returns true if the value to the left if less than the value in the right.
		- Example:
			```
			int a = 10;
			int b = 5;
			a < b; // false
			```
	- Greater than or equal to (\>\=)
		- Definition:
			- Returns true if the value to the left if greater than or equal to the value in the right
		- Example:
			```
			int a = 10;
			int b = 10;
			a >= b; // true
			```
	- Less than or equal to (\<\=)
		- Definition:
			- Returns true if the value to the left if less than or equal to the value in the right
		- Example:
			```
			int a = 10;
			int b = 20;
			a <= b; // true
			```
			
- Logical
	- Definition:	
		- Used to determine logic by combining one or more comparison operators.
		- Chains multiple conditions, also returns either a true or false, 0 or 1, respectively.
	- Logical AND (&&)
		- Definition:
			- Returns true if both conditions are the true.
		- Example:
			```
			15 > 10 && 25 < 30; // true
			```
	- Logical OR (|)
		- Definition:
			- Returns true if at least one condition is true.
		- Example:
			```
			10 > 15 || 25 < 30; // true
			```
	- Logical NOT (!)
		- Definition:
			- Negates (or flips) the logical value, i.e. !(true) = false, vice versa.
		- Example:
			```
			!(15 > 10 && 25 < 30); // false
			```
		
- Precedence
	- Definition:
		- Order of operations, basically _PEMDAS_ in programming.
	- Order from most important to least important:
		- Parentheses                       -> ()
		- Multiplication, Division, Modulus -> \*, /, %
		- Addition, Subtraction             -> +, -
		- Comparison                        -> >, <, >=, <=
		- Equality                          -> \=\=, \!\=
		- Logical AND                       -> &&
		- Logical OR                        -> ||
		- Assignment                        -> =
		
- Other Operators
	- sizeof
		- Definition:
			- Used to query how many bytes a variable is using, returns an unsigned integer.
