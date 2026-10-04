### < [Back](csharp.md)
# Syntaxes
---
## Statements
- Definition:
	- A statement is a single line (or compound) that performs a single operation, i.e. calling a function, initializing a variable, declaring a loop, etc.
- Note:
	- Every statement must end with a semicolon _;_.
- Example:
```
string myString = "Hello World"; // declaring a variable
Consolle.WriteLine(myString); // print statement
```

## Comments
- Definition:
	- Comments in C# is done by declaring a double frontslash _//_, similar to C-like comments.
- Note:
	- Comments are not compiled into code.
- Syntax:
```
// <comment>
```
- Example:
```
// comment here
```
- Multi-line Comments
	- Definition:
		- Comments spanning multiple lines are inside a _/\*_ and _\*/_ comment.
	- Syntax:
		```
		/*
			<comments>
		*/
		```
	- Example:
		```
		/*
			comment here
		*/
		```

## Numbers and Text
- Text or Strings
    - Definition
        - Text in Java must be wrapped in double quotes " ".
        - While a single character is usually wrapped in single quotes ' '.
    - Example:
        ```
        string myString = "string";
        char myChar = 'A';
        ```
- Numbers and Floating points
    - Definition:
        - Unlike strings, numbers don't need to be inside double qoutes, doing so will convert the number into a string.
        - Floating points also do not need any quotations.
    - Example:
        ```
        int myInt = 100;
        float myFloat = 27.9;
        ```