### < [Back](csharp.md)
# User Input
---
- Definition:
	- Gathering user input is mainly done through two methods, using the Console class.
- _.Read()_
	- Definition:
		- Gathers user input.
	- Note:
		- This method collects input until a whitespace is reached, i.e. tab spacing, newlines, etc.
	- Syntax:
		```
		Console.Read();
		```
- _.ReadLine()_
	- Definition:
		- Gathers a whole line of user input.
	- Note:
		- This method collects input until a newline is reached.
	- Syntax:
		```
		Console.ReadLine();
		```
- Note:
	- The _.Read()_ and _.ReadLine()_ methods return a _string._
		- To use the input as a certain data type, the _Convert_ class must be used.
		- Example:
			```
			// to gather int input
			Convert.ToInt32(Console.ReadLine());
			```