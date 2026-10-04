### < [Back](c.md)
# Errors
---
- C Errors
	- Definition:
		- When C encounters an error, it immediately stops the program.
		- Three types of errors:
			- Compile-Time Errors
				- Occurs during compilation time, preventing the file from compiling properly.
				- Mainly due to syntax and type errors.
				- Common examples are:
					- Missing semilcolons
						```
						int x = 5
						```
					- Imcompatible types
						```
						float yes = "Hello";
						```
					- Undeclared variables
						```
						printf(my_value);
						```
			- Runtime Errors
				- Occurs after the program compiles, but encounters sudden crashes or unintended behaviors.
				- Common examples are:
					- Division by zero
						```
						int x = 10 / 0;
						```
					- Index out of bounds
						```
						int arr[] = [1];
						arr[10] = "yes";
						```
					- Using freed memory
						```
						int *p_num = malloc(sizeof(int));
						*p_num = 10;
						free(p_num);
						printf(*p_num)
						```
			- Logical Errors
				- Occurs no Compilation Errors or Runtime Errors occur, the output is not accurate to what was supposed to happen.
				- Common examples are:
					- Expecting a sum but the results is a difference
						```
						int x = 10;
						int y = 8;
						printf("Sum: %d", x - y);
						```
		- How to avoid errors?
			- Use meaningful variable names.
			- Avoid typos and spellings.
			- Check for missing semicolons and braces.
			- Read the error messages carefully.
			- Gives valuable information in debugging.
	- Debugging
		- Definition:
			- The process of identifying and fixing errors or bugs present in a program
			- It often includes:
				- Reading error messages.
				- Tracing program flow step by step.
				- Testing small pieces of code independently.
			- Common debugging steps:
				- Printing values for each step.
					- Definition:
						- Mainly used when encountering Logical Errors as it can reveal which part of the program is failing.
					- Example:
						```
						int x = 10;
						printf("%d", x);
						int y = 8;
						printf("%d", y);
						```
				- Using IDEs for debugging
					- Definition:
						- Modern Java IDEs comes with debugging tools, examples: Code::Blocks, Visual Studio, VS Code, etc.
						- These are able to:
							- Add breakpoints
								- Dictates where the program ends for testing
							- Inspect variables in real time
								- It is possible to see the values of variables step by step, throughout the course of the program.
				- Commenting
					- Definition:
						- Using the comment // syntax to rule out problematic lines of code.
					- Example:
						```
						int x = 10;
						
						// float y = "Hello"; -> Error
						
						int n = 10;
						```
				- Looking for typos
					- Definition:
						- Calling for elements can sometimes yield in misspellings of typos
					- Example:
						```
						int myValue = 10;
						
						printf("%d", MyValue); // typo
						```
- C NULL
	- Definition:
		- It is a special value that represents a "null pointer", or a pointer that does not point to anything.
		- C functions can return NULL when something wrong happens, examples are opening a file that does not exists or when _malloc()_ fails allocating memory.
		- Comparing to NULL is a common error mitigation technique, preventing crashes when the pointer points to NULL.
	- Example:
		```
		if p_ptr == NULL {
			printf("error");
		}
		```
- C Error Handling
	- Definition:
		- Used to detect and respond to problems that may arise in the program, preventing crashes or unexpected behaviors.
		- Unlike other languages, C does not have a built-in exception handling, like try-catch in Java or C++.
		- There differing ways to handle errors in C:
			- Using return values
				- Definition:
					- A user-customized return values to indicate certain errors.
				- Example:
					```
					if p_ptr == NULL {
						return 1;
					}
					```
			- Using the _perror()_ function
				- Definition:
					- It prints a custom error, followed by a description of what happened wrong.
				- Syntax:
					```
					perror(<custom_error>);
					```
				- Example:
					```
					if p_ptr == NULL {
						perror("cannot open file");
					}
					```
			- Using _stderror()_ and _errno_
				- Definition:
					- _errno_ is a global variable that stores an error code from the latest failed operation.
						- It is accessible through the _errno.h_ header used with the _stderr()_ function.
					- The _stderr()_ function converts the error code into a readable message.
				- Example:
					```
					if p_ptr == NULL {
						printf(stderror(errno));
					}
					```
				- Common error codes:
					- Error Code   Description
					- ENOENT       No such file or directory
					- EACCES       Permission denied
					- ENOMEM       Not enough memory
					- EINVAL       Invalid argument
			- Using the _exit()_ function
				- Definition:
					- The _exit()_ function exits the program, returning an error code that was given.
					- A return code of 0 is an indicator of success or EXIT_SUCCESS.
					- Any other number corresponds to an error or EXIT_FAILURE.
				- Note:
					- EXIT_SUCCESS AND EXIT_FAILURE are accessible through the _stdlib.h_ header.
			- Using input validation
				- Definition:
					- When a program expecting a certain input, sometimes, it may run into unexpected input.
					- This is used to mitigate any errors encountered due to it.
				- Validating a number range:
					```
					int number;
					do {
						printf("Enter a number from 1 to 5: ");
						scanf("%d", &number);
						while (getchar() != '\n');
					} while (number < 1 || number > 5);
					```
				- Validating text input
					```
					char text[100];
					do {
						printf("Enter text: ");
						fgets(name, sizeof(name), stdin);
						name[strcspn(name, '\n')] = 0;
					} while (strlen(name) == 0);
					```
				- Validating integer input
					```
					int number;
					char input[100];
					while (fgets(input, sizeof(input), stdin)) {
						if (sscanf(input, "%d", number) == 1)} {
							break;
						} else {
							printf("invalid input")
						}
					```