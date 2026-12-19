### < [Back](java.md)
# Exceptions
---
## Java Errors
- Definition:
	- When Java encounters an error, it immediately stops the program.
	- Unlike Exceptions, it cannot be circumvented unless it's fixed.
	- Three types of errors:
		- Compile-Time Errors
			- Occurs during compilation time, preventing the file from compiling properly.
			- Mainly due to syntax and type errors.
			- Common examples are:
				- Missing semicolons.
					```
					int x = 5
					```
				- Incompatible types.
					```
					boolean yes = "Hello";
					```
				- Undeclared variables.
					```
					System.out.print(myValue);
					```
		- Runtime Errors
			- Occurs after the program compiles, but encounters sudden crashes or unintended behaviors.
			- Common examples are:
				- Division by zero.
					```
					int x = 10 / 0;
					```
				- Index out of bounds.
					```
					String arr[] = new String[1];
					arr[10] = "yes";
					```
		- Logical Errors
			- Occurs no Compilation Errors or Runtime Errors occur.
			- The output is not accurate to what was supposed to happen.
			- Common examples are:
				- Expecting a sum but the results is a difference.
					```
					int x = 10;
					int y = 8;
					System.out.print("Sum: ", x - y);
					```
										
	- How to avoid errors?
		- Use meaningful variable names.
		- Avoid typos and spellings.
		- Check for missing semicolons and braces.
		- Read the error messages carefully.
	- As all of this give valuable information when debugging errors.

- Debugging
	- Definition:
		- The process of identifying and fixing errors or bugs present in a program.
		- It often includes:
			- Reading error messages.
			- Tracing program flow step by step.
			- Testing small pieces of code independently.
	- Common debugging steps:
		- Printing values for each step.
			- Definition:
				- Mainly used when encountering Logical Errors.
				- It can reveal which part of the program is failing.
			- Example:
				```
				int x = 10;
				System.out.print(x);
				int y = 8;
				System.out.print(y);
				```
		- Using IDEs for debugging.
			- Definition:
				- Modern Java IDEs comes with debugging tools.
				- Examples of Modern IDEs are IntelliJ IDEA, Eclipse, Netbeans, etc.
				- These IDEs are able to:
					- Add breakpoints.
						- Dictating where the program ends for testing.
					- Inspect variables in real time.
						- Enabled viewing of attribute values step by step.
		- Commenting 
			- Definition:
				- Using the comment _//_ syntax to rule out problematic lines of code.
			- Example:
				```
				int x = 10;
				// float y = "Hello"; -> Error
				String yes = "no";
				```
		- Looking for typos.
			- Definition:
				- Calling for elements can sometimes yield in misspellings or typos.
				- Example:
					```
					int myValue = 10;
					System.out.print(MyValue); // typo
					```

- Java Exception
	- Definition:
		- Different types of problems and errors can occur while a program is running.
			- Yielding different error messages depending on the type.
		- When the program encounters a roadblock or an error, Java immediately stops the program.
			- It then throws an error describing the reason for stopping the program.
		- Unlike Errors, these types of errors are able to be circumvented.
			- Commonly called as Exceptions.
		- These types of errors are "predicted" and have code that runs when the program runs into that error

- Exception handling
	- Java has four keywords for Exception Handling:
		- _try_
			- Definition:
				- Runs a block of code and "tests" it while being executed.
				- Any error messages will be "caught" by the _catch_ statement.
			- Syntax:
				```
				try {...}
				```
			- Example:
				```
				try {
					int x = 100;
					int y = 0;
					System.out.print(x / y); -> Error
				}
				```
		- _catch_
			- Definition:
				- Runs a block of code after the Exception it is "expecting" is caught.
				- It can catch any Exceptions, from broad to specific.
			- Note:
				- The catch statement can also catch Error, but is generally unadvised.
				- Errors are a underlying problem with the program, it is better to solve it to prevent further problems.
			- Syntax:
				```
				catch(<exception> <identifier>) {...}
				```
			- Example:
				```
				catch(Exception e) {
					System.out.print("Error encountered"); // prints when an Exception is triggered
				}
				```
		- _finally_ 
			- Definition:
				- Runs regardless of the result of a _try_-_catch_ statement.
			- Note:
				- It runs after a _try_-_catch_.
			- Syntax:
				```
				finally {...}
				```
			- Example:
				```
				finally {
					System.out.print("try-catch is finished");
				}
				```
		- _throw_
			- Definition:
				- Used to throw Exceptions, typically used together with an Exception type.
				- It can also be used outside a _try_-_catch_ statement.
			- Note:
				- The program will be stopped after an Exception is thrown, unless a catch statement is present.
				- It can also throw Errors but is ill-advised.
			- Syntax:
				```
				throw <objectName> <exceptionClass>;
				```
			- Example:
				```
				throw new Exception;
				```
	- Note:
		- The _try_ and _catch_ keywords must come in as pairs.
			- With the _finally_ statement being optional
			- Syntax:
				```
				try {...}
				catch(<exception> <identifier>) {...}
				// optional
				finally {...}
				```
			- Example:
				```
				try {
					int i = 10 / 0;                       // triggers the ArithmeticException error
				} catch (ArithmeticException e) {
					System.out.print(e);                  // prints after the Exception is triggered
				} finally {
					System.out.print("Program finished"); // runs after the try-catch statement is done
				}
				```
		- Multiple catch blocks are able to be declared in a _try_-_catch_ statement.
			- It can help in handling multiple Exceptions through custom statements.
			- Do note that catch order matters, exceptions closer to the _try_ statement runs first when triggered.
			- It is by convention to declare exceptions from specific to general Exceptions.
			- Example:
				```
				try {
					int arr[] = {1, 2, 3};
					arr[10] = 10;                                       // ArrayIndexOutOfBoundsException
					int yes = 10 / 0;                                   // ArithmeticException
				} catch (ArithmeticException e) {
					System.out.print("arithmetic error"); 
				} catch (ArrayIndexOutOfBoundsException e) {
					System.out.print("arrayindexoutofbounds error"); 
				} catch (Exception e) {
					System.out.print("broad exception");            // runs when previous exceptions are not triggered
				}
				```
		- It is also possible to catch multiple exceptions in a single statement.
			- It is through using the or _|_ operator.
			- It saves space by avoiding repetition
			- Syntax:
				```
				catch(<exception1> | <exception2> e) {...}
				```
			- Example:
				```
				catch (ArithmeticException | ArrayIndexOutOfBoundsException e) {...}
				```
		- try-with-resources
			- Definition:
				- A special implementation of the _try_-_catch_ block.
				- With added support for streams, which it closes automatically after the end of the try block.
			- Syntax:
				```
				try (<stream>) {...}
				```
			- Example:
				```
				try (FileWriter myWriter = new FileWriter("file")) {...}
				```
			- Note:
				- The _catch_ statement is used the same way as a regular _catch_ statement.
				- Used for Exception handling and Error debugging.
				- Example:
					```
					try (FileWriter myWriter = new FileWriter("file")) {
						myWriter.write("idkman");
					} catch (IOException e) {
						System.out.println("idkman"); 
					}
					```