### < [Back](javascript.md)
# JavaScript Data Types
---
- Definition:
	- JavaScript has 8 data types, used to assign variables their data types.
	- It has 7 Primitive, and 1 Non-primitive data types.
- Primitive Data Types:
	- _string_
		- Definition:
			- A series of characters enclosed in quotes.
			- Can either be between single _' '_ or double _" "_ quotes.
		- Example:
			```
			let myText = 'Hello World';
			// or
			let myString = "idkman";
			```
	- _number_
		- Definition:
			- Represents a mathematical value, usually stored as a floating point.
			- Can be declared with or without any decimal _._ places.
		- Example:
			```
			let myNum = 100;
			// or
			let decimal = 3.14;
			```
	- _bigint_
		- Definition:
			- Represents a large integer value, declared by appending a number with the letter _n_.
		- Example:
			```
			let bigNum = 1000000000000n;
			```
	- _boolean_
		- Definition:
			- Represents a _true_ or _false_ value.
		- Example:
			```
			let myBool = true;
			```
	- _undefined_
		- Definition:
			- Represents no assigned value, automatically applied when declaring a variable without any value.
		- Example:
			```
			let x; // undefined
			```
	- _null_
		- Definition:
			- Represents the absence of any object value, denoted by _null_.
		- Example:
			```
			let myVar = null;
			```
	- _symbol_
		- Definition:
			- Guarantees a unique and immutable identifier, used to avoid naming collisions.
			- Declared using the _Symbol()_ function.
		- Example
			```
			let myVar = Symbol('hello');
			```
- Non-primitive Data Types
	- _object_
		- Definition:
			- Objects are a collection of key-value pairs of data.
			- Arrays are a sub-type of Object.
		- Example:
			```
			let myVar = { hello: 'world', idkman: "lumbago" };
			let myArr = [1, 2, 3, 4, 5];
			```
- Other data type concepts
	- Scientific notation (_e_)
		- Definition:
			- Used to write very large or very small numbers, uses the letter _e_ or _E_.
		- Example:
			```
			let largeNum = 10e10; // same as 10 x 10^10
			// or
			let smallNum = 10e-10f; // same as 10 x 10^-10
			```