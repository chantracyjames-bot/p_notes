
### < [Back](javascript.md)
# Variables
---
- Definition:
	- Variables are containers for storing data (or literals).
	- Similar to Python, in JavaScript, variables are automatically assigned data types.
	- Refer to [data-types.md](../javascript/data-types.md) for JavaScript data types.
- Declaration and Initialization:
	- Definition:
		- To declare a variable, the _let_ or _const_ keywords and the name (or identifier) of the variable is required.	       
		- _let_
			- Definition:
				- The _let_ keyword is used for variables that changes in value throughout the declared block scope.
			- Syntax:
				```
				let myVariable = 'Hello';
				myVariable = 'World';
				```
		- _const_
			- Definition:
				- The _const_ keyword is used for variables that does not change in value throughout the declared block scope.
			- Syntax:
				```
				let myVariable = 'Hello';
				myVariable = 'World'; -> Error
				```
	- Note:
		- Refer to [syntaxes.md](../javascript/syntaxes.md) for block scopes.
	- Rules for variable declaration:
		- Variables must have a name.
			- Also called as an identifier.
			- It is not possible to declare a variable without a name, trying to do so results in an error.
			- Example:
				```
				let = 'test'; -> Error
				```
		- Variable names can contain letters, numbers, underscores *_* or dollar signs _$_.
			- Note:
				- Variable names cannot start with a number.
			- Example:
				```
				let 123myNum; -> Error
				let myNum9000;  -> Valid
				```
		- Variable names must not contain any special characters.
			- Examples are @, #, %, ~, etc.
		- Variable names must start with either a letter, an underscore *_* or a dollar sign _$_.
			- Variable names cannot use reserved names.
			- Examples are _let_, _const_, etc.
		- Variables must be declared using the _let_ or _const_ keyword.
			- Example:
				```
				myVar = 'idk'; -> Error
				```
	- Conventions in naming variables
		- In JavaScript, camelCase is the preferred method of naming variables and attributes
			- Example: myVar, floatValue, currentTemperature, etc.
		- Variable names must match their purpose, as it makes reading variable easy to understand.
			- Example: myNum, varSum, etc.
	- Syntax:
	```
	<let> <variableName>;
	```
	- Example:
	```
	let myNum;
	```
	- Note
		- _const_ variables must have a value assigned to them during declaration.
			- No value declaration only works with _let_ variables, not _const_ variables due to it requiring a value when declared.
			- Example:
				```
				const MY_VAR; -> Error
				```
		- It is possible to declare a value alongside the variable.
			- Syntax:
				```
				<let> <variableName1> = <value>;
				```
			- Example:
				```
				let myChar = 'I';
				```
		- It is possible to declare more than one variable in a single statement.
			- Note that the it is only possible to declare multiple variables with the same declaration.
			- Syntax:
				```
				<let | const> <variable1Name>, <variable2Name>, <variable3Name>;
				```
			- Example:
				```
				let testString, tryString, yesString;
				```
		- It is possible to declare values alongside the variables in a multi-variable declaration.
			- Syntax:
				```
				<let | const> <variable1Name> = <variable1Value>, <variable2Name> = <variable2Value>;
				```
			- Example:
				```
				let myString = 'Hello World', myString = 'idkman', kjakyuih = 'lumbago';
				```
		- It is possible to automatically declare a variable when it is first used.
			- Do notes that this method of declaration is generally not recommended.
			- Modern JavaScript does not allow this behavior.
			- Example:
				```
				myVar = 10;
				```
		- It is possible to use the _var_ keyword to declare variables.
			- This keyword was used before the _let_ and _const_ keywords were introduced.
			- Modern JavaScript does not recommend any use of this keyword.
			- Example:
				```
				var myVar = 'Hello World';
				```

- Access and Modification
    - Definition:
        - The values of a variable are accessible through calling their name.
	- Syntax:
		```
		<variableName>;
		```
	- Example:
		```
		myFloat; // 3.14
		```
    - Using the same concept, it is possible to change the values of a variable.
        - Syntax:
            ```
            <variableName> = <newValue>;
            ```
        - Example:
            ```
            myFloat = 1.11;
            ```
        - Note:
            - This only works if the variable is declared using the _let_ keyword.
	            - Reassigning the value of a _const_ variable results into an error.
	            - Example:
		            ```
		            const MYVAR = 10;
		            MY_VAR = 999;      -> Error
		            ```
            - It is possible to assign a different data type to a variable in JavaScript.
	            - Similar to Python, they are both dynamically typed.
	            - Example:
		            ```
		            let myVar = 'Hello'; // inferred as a string
		            myVar = 1000;        // inferred as a number
		            ```
    - It is possible to set (or declare) the value of variable equal to another, only if they are the same data type.
        - syntax:
            ```
            <let | const> <variable1Name> = <variable2Name>;
            ```
        - example:
            ```
            const MY_STRING = myText;
            ```