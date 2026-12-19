### < [Back](javascript.md)
# Syntaxes
---
## Statements
- Definition:
    - A statement is a single line (or many) that performs a single operation, i.e. calling a function or method, initializing a variable, declaring a loop, etc.
    - Every statement in JavaScript must end with a semicolon ;_.
- Syntax:
    ```
    <statement>;
    ```
- Example:
    ```
    let myString = "Hello World"; // semicolon ends the statement
    let myNum = 28;
    ```
## Comments
- Single-line Comments
	- Definition:
		- Single-line comments in JavaScript is done by using double front-slashes _//_.
		- Any text between two front-slashes _//_ are not executed.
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
		- Comments spanning multiple lines in JavaScript is done using a front-slash _/_ and an asterisk _*_.
		- Any text between _/*_ _*/_ is treated as a comment
	- Note:
		- Comments are not compiled into code.
	- Syntax:
		```
		/*
		<comment>	
		*/
		```
	- Example:
		```
		/*
		comment
		here
		*/
		```
## Case-sensitivity
- Definition:
	- JavaScript is case-sensitive when it comes to naming.
	- let and LET are different things.
## Numbers and Text
- Numbers
	- Definition:
		- Numbers in JavaScript don't need to be encased in quotes, doing so will convert them into string.
	- Example:
		```
		let myNum = 100;
		let yes = 1.0;
		```
- Text
	- Definition:
		- Text in JavaScript must be wrapped in either single or double quotes.
			- single quotes ' '
			- double quotes " "
	- Example:
		```
		let my_string = 'Hello World';
		let idkman = "lumbago";
		```

## Scope
- Definition:
    - By default, the compiler compiles code from the top to bottom, first line until the last line.
    - Calling a variable that is not defined until later in the code will throw an error.
- Example:
    ```
    let sum = x + 10; -> Error
    let x = 10;       // x is declared later in the code
    ```
- Block scope
    - Definition:
        - Are statements inside a block of code, variables inside a block scope only exists inside that code block.
        - Trying to access a variable inside a block scope from the outside will through an error.
    - Example:
        ```
        {
            let x;      // variable only exists inside of myFunc
        }
        x = 10;         -> Error
                        // trying to access an element that is not in scope
        ```
	- Note:
		- The _var_ keyword is special as it ignores block scopes.
			- It will always be at a global scope.
			- Example:
				```
				{
					var num = 10;
				}
				console.log(num); -> Valid
				```
		- Redeclaration of _let_ and _const_ variables are not allowed in the same block scope, unlike _var_ variables.
			- Example:
				```
				{
					let myNum = 10;
					let myNum = 100; -> Error
				}
				{
					var myVar = 10;
					var myVar = 'Hello World'; -> Valid
				}
				```
	- Hoisting
		- Definition:
			- Variables declared later on the block scope is hoisted at the top of the block.
			- Meaning, they are able to be initialized and accessed before they are declared.
		- Example:
			```
			myVar = "Hello World"; -> Valid
			var myVar;
			```
		- Note:
			- _let_ and _const_ variables are hoisted to the top of the block scope but are not initialized.
				- Trying to access these variables results into an error.
				- Example:
					```
					console.log(MY_VAR); -> Error
					const MY_VAR = 100;
					```
			- _var_ variables are able to be hoisted to the top of the block scope are are initialized as _undefined_.
				- Example:
					```
					console.log(myVar); // undefined
					var myVar
					```
- Function and Loop scope
    - Definition
        - Similar to block scope, variables declared inside a function or loop will only exist inside that code block.
        - Calling the variable from the outside will result in an error.
    - Example:
        ```
        while(true) {
            let x = 10; // variable only exists inside the code block
            break;
        }
        x = 100;        -> Error
        ```
## Naming Conventions
- Definition:
    - There are industry conventions when naming certain elements in JavaScript.
- Attributes and Variables:
    - Usually declared in camelCase.
    - Example:
        ```
        let myNum;
        let myString;
        ```
- Methods and Functions:
    - Usually declared in camelCase.
    - Example:
        ```
        myMethod();
        myFunction();
        ```
- Filenames:
    - usually declared in kebab-case.
    - Example:
        ```
        ./my-js-program.js
        ./hello-world.js
        ```
- Classes:
    - Classes follow the PascalCase naming scheme.
    - Example:
        ```
        class MyClass {...}
        ```
- Constants (_const_):
    - Constant values follow the SCREAMING_SNAKE_CASE naming scheme.
    - Example:
        ```
        const MY_MESSAGE = "hi";
        ```