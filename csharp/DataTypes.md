### < [Back](csharp.md)
# Data Types
---
- Primitive Data Types
	- int
		- Definition:
			- Stores integers or whole numbers without decimals, ranging from -2,147,483,648 to 2,147,483,647.
		- Note:
			- By default, all numbers are _int_ except in the cases where it is explicitly declared as another type.
		- Example:
			```
			100
			```
	- long
		- Definition:
			- Stores integers or whole numbers without decimals, ranging from -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807.
		- Note:
			- To declare a number as a _long_ value, the 'L' suffix is added to the number.
		- Example:
			```
			9223372036854775808L
			```
	- float
		- Definition:
			- Stores floating point numbers or decimal numbers, with a precision of 6 to 7 decimal digits.
		- Note:
			- To declare a number as a _float_, the 'F' suffix is added to the number.
		- Example:
			```
			3.1415F
			```
	- double
		- Definition:
			- Stored floating point numbers or decimal numbers, with a precision of 15 decimal digits.
		- Note:
			- To declare a number as a _double_, the 'D' suffix is added to the number.
		- Example:
			```
			1.23456789D
			```
	- char
		- Definition:
			- Stores single characters, must be enclosed in single quotes _' '_.
		- Example:
			```
			'A'
			```
	- string
		- Definition:
			- Stores text or a series of characters, must be enclosed in double quotes _" "_.
		- Example:
			```
			"Hello World"
			```
	- bool
		- Definition:
			- Stores values that is one of either states, _true_ or _false_.

- Other Data Type concepts
	- Scientific notation (_e_)
		- Definition:
			- Used to write very large or very small numbers, uses the letter _e_ or _E_.
		- Example:
			```
			double large_num = 10e10;  // same as 10 x 10^10
			// or
			float small_num = 10e-10f; // same as 10 x 10^-10
			```
	- Type casting
		- Definition:
			- Data types are able to be converted into another type, either widening casting or narrowing casting.
		- Widening casting
			- Definition:
				- From a smaller type to a larger type, done automatically without data loss.
				- char -> int -> long -> float -> double
			- Example:
				```
				byte small_to_large = 100;
				int large_type = small_to_large;
				```
		- Narrowing casting
			- Definition:
				- From a larger type to a smaller type, done manually due to possible data loss.
				- double -> float -> long -> int -> char
			- Example:
				```
				float large_to_small = 903.54f;
				short small_type = (short) large_to_small; // has to be manually type casted using (<data_type>)
				```
	- Type conversions
		- Definition:
			- Converts data types from one type to another.
			- Uses the _Convert_ class to convert from one data type to another.
		- Methods
			- _.ToBoolean()_
				- Definition:
					- Converts a value into its _bool_ equivalent.
				- Syntax:
					```
					Convert.ToBoolean(<value>);
					```
				- Example:
					```
					Convert.ToBoolean(1); // true
					```
			- _.ToDouble()_
				- Definition:
					- Converts a value into its _double_ equivalent.
				- Syntax:
					```
					Convert.ToDouble(<value>);
					```
				- Example:
					```
					Convert.ToDouble("3.14");
					```
			- _.ToInt32()_
				- Definition:
					- Converts a value into its _int_ equivalent.
				- Syntax:
					```
					Convert.ToInt32(<value>);
					```
				- Example:
					```
					Convert.ToIbt32("312");
					```
			- _.ToInt64()_
				- Definition:
					- Converts a value into its _long_ equivalent.
				- Syntax:
					```
					Convert.ToInt64(<value>);
					```
				- Example:
					```
					Convert.ToInt64("3.14");
					```
			- _.ToString()_
				- Definition:
					- Converts a value into its _string_ equivalent.
				- Syntax:
					```
					Convert.ToString(<value>);
					```
				- Example:
					```
					Convert.ToString(100000);
					```