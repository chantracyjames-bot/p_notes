### < [Back](c.md)
# Data Types
---
- Primitive Data types
	- int
		- Definition:
			- Whole numbers, contains no decimals.
			- Size of 2 or 4 bytes.
		- Example:
			```
			int x = 1000;
			```
	- float
		- Definition
			- Decimal numbers, can store up to 6-7 decimal places.
			- Size of 4 bytes.
		- Note:
			- Declaring a value as a float requires the _f_ or _F_ suffix to declare a value as float.
		- Example:
			```
			int y = 3.141592f;
			```
	- double
		- Definition:
			- Decimal numbers, can store up to 15 decimal places.
			- Size of 8 bytes.
		- Note:
			- A double can be declared with the _d_ or _D_ suffix, commonly when casting
			- Decimals in C default to being doubles.
		- Example:
			```
			int y = 23456789101112;
			```
	- char
		- Definition:
			- Stores a single character or a Unicode escape sequence, refer to [syntaxes.md](../c/syntaxes.md) for escape code sequences and ASCII characters.
			- ASCII characters are not required to be enclosed, e.g. 68.
			- Letters requires to be encased in single quotes _' '_.
		- Note:
			- Storing multiple characters only stores the last letter.
				- Example:
					```
					char my_char = 'hello'; // 'o'
												 // other preceding characters gets discarded
					```
		- Example:
			```
			char z = 'Y';
			char ASCII = 66; // B
			```
		
- Extended Data Types
	- short int
		- Definition:
			- Whole numbers, ranges from -32,768 to 32,767 with a size of 2 bytes.
		- Example:
			```
			short x = 32767;
			```
	- unsigned int
		- Definition:
			- Positive whole numbers, stores up to 65,535 or 4,294,967,295 with a size of size of 2 or 4 bytes.
		- Example:
			```
			unsigned int x = 4294967295;
			```
	- long
		- Definition:
			- Whole numbers, ranges from -2,147,483,648 to 2,147,483,647 (Windows) or -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 (Unix-like) with a size of 4 or 8 bytes, Windows or Unix-like respectively.
		- Note:
			- Declaring a value as a long requires the _l_ or _L_ suffix to declare the value as a long.
		- Example:
			```
			long x = 9223372036854775807L;
			```
	- long long
		- Definition:
			- Whole numbers, ranges from -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 with a size of 8 bytes.
		- Note
			- Declaring a value as a long long requires the _ll_ or _LL_ suffix to declare the value as a long long.
		- Example:
			```
			long long x = 9223372036854775807LL;
			```
	- unsigned long
		- Definition:
			- Positive whole numbers, stores up to 4,294,967,295 (Windows) or 18,446,744,073,709,551,615 (Unix-like) with size of 4 or 8 bytes, Windows or Unix-like, respectively.
		- Note:
			- Declaring a value as an unsigned long requires the _ul_ or _UL_ suffix to declare the value as unsigned long.
		- Example:
			```
			unsigned long x = 18446744073709551615UL;
			```
	- unsigned long long
		- Definition:
			- Positive whole numbers, stores up to 18,446,744,073,709,551,615 with a size of 8 bytes.
		- Note:
			- Declaring a value as an unsigned long long requires the _ull_ or _ULL_ suffix to declare the value as unsigned long long.
		- Example:
			```
			unsigned long long x = 18446744073709551615ULL;
			```
	- long double
		- Definition:
			- Decimal numbers, can store up to 19 decimal places (Intel-based Linux), stores up to 1.7976931348623157e+308 (Windows) or 1.18973149535723176502e+4932 (Intel-based Linux) or 1.189731495357231765085759326628007016e+4932 (IEEE 754 with 34 decimal places precision)
		- Note:
			- Declaring a value as a long double requires the _l_ or _L_ suffix to declare the value as a long double as without it, it will be truncated as a normal double.
		- Example:
			```
			long double y = 3.14159265358979323846L;
			```

- Other Data Types
	- string
		- Definition:
			- Technically not a data type since C does not have a native string data type.
		- Syntax:
			```
			// explicit declaration
			char <variable_name>[<size>];
		
			// implicit declaration
			char <variable_name> = <value>
			```
		- Example:
			```
			// explicit declaration
			char my_string[10];

			// implicit declaration
			char my_string[] = "Hello World"
			```
		- Note:
			- C uses a char array to act as a string.
			- Unlike a normal char, char arrays requires double quotes instead of single quotes as another way to declare char arrays.
				- Example:
					```
					char my_string[] = {'H', 'e', 'l', 'l', 'o', ' ', 'W', 'o', 'r', 'l', 'd', '\0'}; // "Hello World"
					```
				- Note
					- '\0' is a null terminating character, it tells C that reaching it means it's at the end of the string.
						- It is automatically declared when using the double quotes to declare strings since strings in C are actually char arrays, it is possible to treat them as such, i.e. accessing through their index, modifying values, etc.
					- Using special characters, like _""_, _''_, or _\\_ inside a string will result in an error.
						- To bypass this, refer to escape sequences for special character declaration in a string.
				- Example:
					```
					char my_string[] = "idkman";
					my_string[5]; // 'n' 
					
					char my_string[] = "Hello World";
					my_string[0] = 'G'; // "Gello World"
					```
	- bool
		- Definition:
			- A boolean value, either true or false or a 1 or 0, respectively.
			- Any number other than 0 is considered as true, since booleans can technically be an integer.
			- Uses the _"%d"_ for printing.
		- Note:
			- Using this data type requires the _stdbool.h_ header library.
			- Booleans can be used without the standard library, using int instead of bool.

- Other Data Type concepts
	- Format specifiers
		- Definition:
			- Usually used in _printf()_ or _scanf()_ functions.
		- Formats:
			- _%d_   - for integers (or _%i_)
			- _%s_   - for strings
			- _%c_   - for chars
			- _%f_   - for floats (or _%F_)
			- _%lf_  - for doubles
			- _%z_   - length modifier
			- _%hd_  - for short int
			- _%u_   - for unsigned integer
			- _%ld_  - for long int
			- _%lld_ - for long long int
			- _%lu_  - for unsigned long int
			- _%llu_ - for unsigned long long int
			- _%Lf_  - for long double
			- _%p_   - for pointer values
		- Note:
			- Adding a .\<value> on any decimal numbers will reduce (or increase) the number of decimals.
				- \<value> dictates how many decimals places are needed.
			- Example:
				```
				float my_num = 1.5;
				
				print("%f", my_num); // 1.500000
				print("%.3f", my_num); // 1.500
				```
			- _%zu_ is required for short int, unsigned int, long int, long long int, unsigned long int, unsigned long long int and long double when using the sizeof operator.
	- Scientific notation (_e_)
		- Definition:
			- Used to write very large or very small numbers, uses the letter _e_ or _E_.
		- Example:
			```
			double large_num = 10e10; // same as 10 x 10^10
			// or
			float small_num = 10e-10f; // same as 10 x 10^-10
			```
	- Type casting
		- Definition:
			- Data types are able to be converted into another type, either widening casting or narrowing casting.
		- Widening casting
			- Definition:
				- From a smaller type to a larger type, done automatically without data loss.
				- byte -> short -> char -> int -> long -> float -> double
			- Example:
				```
				byte small_to_large = 100;
				int large_type = small_to_large;
				```
		- Narrowing casting
			- Definition:
				- From a larger type to a smaller type, done manually due to possible data loss.
				- double -> float -> long -> int -> char -> short -> byte
			- Example:
				```
				float large_to_small = 903.54f;
				short small_type = (short) large_to_small; // has to be manually type casted using (<data_type>)
				```
	- Type conversions
		- Definition:
			- Converts data types from one type to another.
			- There are two types of conversion.
		- Implicit Conversion
			- Definition:
				- Automatic conversion of values.
			- Example:
				```
				float my_num = 7; // assigned an int to a float variable
				printf("%f", my_num); // 7.000000
				```
			- Note:
				- Adding a float value to an int variable will round it down.
		- Explicit Conversion
			- Definition:
				- Manual conversion of values, done by adding the data type enclosed in parentheses.
			- Example:
				```
				float my_num = (float) 5 / 2; // assigned an int but declared as a float to a float variable
				
				printf("%f", my_num); // 2.500000
				```
