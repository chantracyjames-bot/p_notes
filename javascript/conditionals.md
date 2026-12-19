### < [Back](javascript.md)
# Conditionals
---
- Definition:
	- Conditional statements control the flow of the program.
	- It uses boolean as the logic with conditional operations controlling the result of the conditional statements.
	- All conditional operators must return a boolean value.
- Note:
	- All values in JavaScript are able to represent a truth value, referred to as "truthy" values.
- Types of conditional statements
	- _if_
		- Definition:
			- An _if_ statement only runs the code block if the condition is _true_ or is a truthy value.
		- Syntax:
			```
			if (<condition>) {
				<statements> 
			}
			```
		- Example:
			```
			if (10 > 29) {
				console.log("no"); // runs since condition is true
			}
			// or
			if ("Hello World") {
				console.log("yes"); // string is not empty, evaluates to true
			}
			```
	- _else if_
		- Definition:
			- An _else if_ statement offers another condition other than the _if_ statement.
			- It has a similar syntax to the _if_ statement.
		- Syntax:
			```
			else if (<condition>) {
				<statements>
			}
			```
		- Example:
			```
			if (7 < 2) {
				console.log("no");  // does not run since condition is false
			}
			else if (9 > 2) {
				console.log("yes"); // runs since condition is true
			}
			```
	- _else_
		- Definition:
			- An _else_ statement runs if all of the conditions return _false_.
			- If the _if_ and _else if_ statements did not run, the _else_ statement will run as a last resort.
		- Syntax:
			```
			else {
				<statements>    
			}
			```
		- Example:
			``` 
			if (1 > 9) {
				console.log("no");    // does not run since condition is false
			}
			else {
				console.log("maybe"); // runs since all condition are false  
			}
			```
	- _switch_
		- Definition:
			- An alternative approach to _if_-_else if_-_else_ statements, as it offers a clean and organized approach to conditional operations.
		- Syntax:
			```
			switch (<expression>) {
				case <condition>:
					<statements>
					break;
				default:
					<statements>
					break;
			}
			```
		- Example:
			```
			let num = 10;
			switch (num) {
				case num <= 9:
					console.log("no");
					break;
				case num >= 11:
					console.log("yes");
					break;
				default:
					console.log("maybe");
					break;
			}
			```
		- Note:
			- The _case_ condition is similar to the _if_ and _else if_ statements, being a conditional statement in and of itself.
				- It only runs if the code block if is _true_.
			- The _break_ statement is required to end the case statements as if it not present, it will run other case conditions instead of stopping when reaching the first _true_ condition.
			- The _default_ condition is similar to the _else_ statement, it only runs if all case conditions are _false_.
- Chaining and Nesting
	- Definition:
		- Conditional statements are able to be chained together.
		- For instance, an _if_, _else if_, and _else_ statements are about to become an _if-else if-else_ statement.
	- _if_-_else_
		- Definition:
			- A combination of the _if_ and _else_ statements.
		- Example:
			```
			if (90 === 12) {
				console.log("no");
			}
			else {
				console.log("maybe");    
			}
			```
	- _if_-_else if_-_else_
		- Definition:
			- A combination of the _if_, _else if_ and _else_ statements.
		- Example:
			```
			if (90 === 12) {
				console.log("no");
			}
			else if (75 !== 89) {
				console.log("yes");
			}
			else {
				console.log("maybe");    
			}
			```
- Nested Conditional Statements
	- Definition:
		- It is possible to nest conditional statements inside of each other.
		- An _if_ statement is able to be inserted to another _if_ statement, or even in a _switch_ statement.
	- Example:
		```
		if (100 === 1) {
			if (32 < 1) {
				console.log("idkman");
			}
		}
		```
- Ternary Operators
	- Description:
		- It is possible to declare a short form _if_, _else if_, and _else_ statements using a special syntax.
		- A ternary operator is like an on the fly version of an _if_-_else_ statement.
	- Note:
		- It is generally unadvised to use ternary operators when dealing with complex operations, it can lead to the code base being unreadable.
	- Short-hand _if_-_else_
		- Definition:
			- Mainly used to determine the value of a variable without declaring an _if_-_else_ statement
		- Syntax:
			```
			<condition> ? <expressionIfTrue> : <expressionIfFalse>;
			```
		- Example:
			```
			let idkman = (1 === 1) ? true : false;
			```
	- Short-hand nested _if_-_else_
		- Definition:
			- A nested ternary operator that acts like a _if_-_else if_-_else_ statement.
		- Syntax:
			```
			<condition> ? <expressionIfTrue> : <condition> ? <expressionIfTrue> : <expressionIfFalse>;
			```
		- Example:
			```
			let lumbago = (1 < 2) ? 2.13 : (3 < 2) ? 2.43 : 3.14;
			```
- Strict Comparison
	- _\=\=\=_
		- Definition:
			- JavaScript uses the _\=\=\=_ operator for strict equality.
			- Meaning, it requires that both values must be equal and of the same type.
		- Example:
			```
			let firstValue = 100;
			let secondValue = "100";
			if (firstValue === secondValue) { // this condition becomes false
													 // the first value is a number, the second it not
				console.log("Hello");
			}
			```
		- Note:
			- JavaScript's _\=\=_ requires that both values are the same value regardless of their data type.
				- The _\=\=_ operator converts the second value to the same type as the first value.
				- Example:
					```
					let firstValue = 100;
					let secondValue = "100";
					if (firstValue == secondValue) { // secondValue gets converted into a number, 100
						console.log("Hello World');   // this code runs
					}
					```
			- The _switch_ statement uses strict equality to compare values.
	- _!\=\=_
		- Definition:
			- JavaScript uses the _!\=\=_ operator for strict inequality.
			- Acts similarly to the _\=\=\=_ operator wherein, it converts the second value into the type of the first value.
		- Example:
			```
			let firstValue = 50;
			let secondValue = "50";
			if (firstValue !== secondValue) { // this code runs as the first value is a number, the second is not
				console.log("Hello World");
			}
			```
		- Note:
			- JavaScript's _!\=_ requires that both values are the same value regardless of their data type.
				- The _\!\=_ operator converts the second value to the same type as the first value.
				- Example:
					```
					let firstValue = 100;
					let secondValue = "100";
					if (firstValue == secondValue) { // secondValue gets converted into a number, 100
						console.log("Hello World');   // this code does not run
					}
					```