### < [Back](csharp.md)
# Strings
---
- Definition:
	- Are used for storing text, through the _string_ data type.
	- The _string_ data type is used to store a collection of _char_ type characters.
	
- Example:
	```
	"This is a string"
	```
	
- Note:
	- Strings must be surrounded by double quotes _""_ to be considered as a valid _string_ type.
	- String lengths are able to be queried through the use of the _.Length_ property.
		- Syntax:
			```
			<string>.Length;
			```
		- Example:
			```
			"Hello".Length; // 5
			```
	
- String Concatenation
	- Definition:
		- Used to combine two string values, effectively adding them together.
		- Can be done through the _+_ operator or the _.Concat()_ method.
	- Syntax:
		```
		<string1> + <string2>;
		// or
		String.Concat(<string1>, <string2>);
		```
	- Example:
		```
		"Hello " + "World";               // "Hello World"
		// or
		String.Concat("Hello ", "World"); // "Hello World"
		```
	
- String Interpolation
	- Definition:
		- Another approach of string concatenation.
		- Substitutes the values of variables into placeholders in a string.
		- To interpolate strings, the _$_ is used before the double quotes _""_.
		- Similar to placeholder strings in Python.
	- Note:
		- Spaces are not accounted for, unlike with concatenation;
	- Syntax:
		```
		$"{<value>}"
		```
	- Example:
		```
		string word = "World";
		$"Hello {word}";       // "Hello World"
		```
	
- Accessing Strings
	- Definition:
		- Like normal arrays, strings are able to be accessed through indexes inside square brackets _[]_.
	- Syntax:
		```
		"Hello World"[0]; // 'H'
		```
	
- Methods:
	- _.Concat()_
		- Definition:
			- Used to concatenate two strings, an alternative to the _+_ operator.
		- Syntax:
			```
			String.Concat(<string1>, <string2>);
			```
		- Example:
			```
			String.Concat("Hello ", "World"); // "Hello World"
			```
	- _.Substring()_
		- Definition:
			- Extracts characters from a string, returning a new string.
		- Note:
			- The arguments that this method takes is both an required and optional, respectively.
			- An empty second argument leads to the string being copied from the starting index until the end of the string.
		- Syntax:
			```
			<string>.Substring(<startIndex>);
			// or
			<string>.Substring(<startIndex>, <length>);
			```
		- Example:
			```
			"Hello World".Substring(6);    // "World"
			// or
			"Hello World".Substring(6, 2); // "Wo"
			```
	- _.ToLower()_
		- Definition:
			- Returns a copy of a string in a lowercase form.
		- Syntax:
			```
			<stringValue>.ToLower();
			```
		- Example:
			```
			"Hello World".ToLower(); // "hello world"
			```
	- _.ToUpper()_
		- Definition:
			- Returns a copy of a string in a uppercase form.
		- Syntax:
			```
			<stringValue>.ToUpper();
			```
		- Example:
			```
			"Hello World".ToUpper(); // "HELLO WORLD"
			```
			