### < [Back](c.md)
# Syntaxes
---
## Statements
- Definition:
	- A statement is a single line (or compound) that performs a single operation, i.e. calling a function, initializing a variable, declaring a loop, etc.
- Note:
	- Every statement must end with a semicolon _;_.
- Example:
```
char my_string[] = "Hello World"; // declaring a variable
printf("%s", my_string); // print statement
```
## Comments
- Single-line Comments
	- Definition:
		- Single-line comments in C is done by using double front-slashes _//_.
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
		- Comments spanning multiple lines in C is done using a front-slash _/_ and an asterisk _*_.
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
## Case-sensitive
- Definition:
	- C is case-sensitive when it comes to naming.
	- true and True are not the same thing.
## Numbers and text
- Strings and Text
	- Definition:
		- Text in C must be wrapped in double quotes _" "_.
		- A single character (char) is usually wrapped in single quotes _' '_.
	- Example:
		```
		char my_string[] = "idkman" // string
		char my_char = 'Z' // char
		```
- Numbers
	- Definition:
		- Numbers doesn't need to be inside quotations, doing so will convert the number into a string.
	- Example:
		```
		int my_num = 100 // int
		int my_float = 3.14 // floats
		```
## Scope
- Code blocks
	- Definition:
		- Blocks or groups of code are often encased in curly braces _{ }_.
		- It is recommended to encase blocks of code that is connected to each other in code blocks to group them.
		- An example is an if, else if, else statements, and even in iterative statements.
	- Note:
		- Without a code block, only the first line will get executed as part of the statement and any succeeding lines will get ignored or get executed outside of the statements.
			- Example:
				```
				if (true)
					printf("yes") // gets executed
					printf("no") // does not get executed
				```
## Naming conventions
- Definition:
	- There are industry standard when naming certain elements in C
- Variables
	- Definition:
		- Usually in snake_case.
	- Example:
		```
		int my_string;
		char my_num[];
		```
- Functions
	- Definition:
		- Usually in snake_case.
	- Example:
		```
		my_function();
		sum_all();
		```
- Filenames and folders
	- Definition:
		- Usually in snake_case.
	- Example:
		```
		my_program.c
		idkman.c
		```
- Enums
	- Definition:
		- Usually in snake_case
	- Example:
		```
		enum my_enum {...}
		enum constants_enum {...}
		```
- Pointers
	- Definition:
		- Usually in snake_case with a prefix of p_.
	- Example:
		```
		int *p_num_ptr;
		
		float *p_idk_ptr;
		```
- Structs
	- Definition:
		- Usually in snake_case with a suffix of \_t or \_s.
	- Example:
		```
		struct my_struct_t {...}
		typedef struct idkman_s {...}
		```
- Constants (const) and enum values
	- Definition:
		- Since enum values are similar to const variables, both follow the SCREAMING_SNAKE_CASE.
	- Example:
		```
		const MY_VAR;
		enum my_enum {
			IDKMAN,
			LUMBAGO
		}
		```
# Scope
- Definition:
	- By default, the compiler compiles code from the top to bottom, first line until the last line.
	- Calling a variable that is not defined until later in the code will throw an error
		- Example:
			```
			printf(x + 10); -> Error
			int x = 10; // defined later while called before declared
			```
- Block scope
	- Definition:
		- Are statements inside a block of code, variables inside a block scope only exists inside that code block.
		- Trying to access a variable inside a block scope from the outside will throw an error.
	- Example:
		```
		If (true) {
			int x = 10;
		}
		printf("%d", x) -> Error
		```
- Loop scope
	- Definition:
		- Like block scope, variables inside a loop (e.g. for loops) are only accessible inside of it.
		- Trying to access it outside the code block will throw an error.
	- Example:
		```
		while(true) {
			int i = 10;
			break;
		}
		printf("%d", i) -> Error
		```
## Escape sequences
- _\n_
	- The most common escape sequence, it represents a new line.
- _\t_
	- It represents a horizontal tab rule.
- _\\\\_
	- Represents a single backslash as text.
- _\\"_
	- Represents a double quote as text.