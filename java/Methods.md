### < [Back](java.md)
# Methods
## Built-in Methods
---
### main()
- Definition:
	- The main method in Java.
	- It is the entry point of the program.
	- This is where the statements are first read and executed.

### System class methods
- _.print()_
    - Definition:
        - Prints text to the screen, using the _stdout_ call.
    - Syntax:
        ```
        System.out.print(<value>);
        ```
    - Example:
        ```
        System.out.print("Hello World"); // Hello World
        ```
- _.println()_
    - Definition:
        - Prints text to the screen, and adds a new line after each statement.
    - Syntax:
        ```
        System.out.println(<value>);
        ```
    - Example:
        ```
        System.out.println("Hello World"); // Hello World\n
        ```
### String class methods
- _.charAt()_
    - Definition:
        - Queries the character at a specified index of a _String_ value, returning a _char_ value corresponding to that index in the _String_ value.
    - Syntax:
        ```
        <string>.charAt(<index>);
        ```
    - Example:
        ```
        "idkman".charAt(1); // 'd'
        ```
- _.codePointAt() _
    - Definition:
        - Queries the Unicode code of a character at a specified index of a _String_ value, returns an _int_ value that is able to be cast as a _char_ value.
    - Syntax:
        ```
        <string>.codePointAt(<index>);
        ```
    - Example:
        ```
        "idkman".codePointAt(1);    // 100
        ```
- _.codePointBefore()_
    - Definition:
        - Queries the Unicode code of a character before a specific index of a _String_ value, returns an _int_ value that is able to be cast as a _char_ value
    - Syntax:
        ```
        <string>.codePointBefore(<index>);
        ```
    - Example:
        ```
        "idkman".codePointBefore(1); // 106
        ```
- _.codePointCount()_
    - Definition:
        - Queries the number of Unicode characters found inside a _String_ value, requires a start index and end index.
        - Returns an _int_ value representing the amount of Unicode characters.
    - Note
        - The end index is exclusive and the start index is inclusive.
    - Syntax:
        ```
        <string>.codePointCount(<startIndex>, <endIndex>);
        ```
    - Example:
        ```
        "idkman".codePointBefore(0, 6); // 6
        ```
- _.compareTo()_
    - Definition:
        - Used to compare two _String_ values by their lexicography, positive values indicate that the first _String_ value is greater that the second _String_ value.
        - Uses either in Unicode value or number of Unicode characters.
    - Note
        - If the Unicode value is higher, the difference between it and the corresponding Unicode character at the same index in the second String is given.
            - Example: 'F' and 'A', 'F' is higher than 'A' by 4, so it returns 4.
        - If the number of Unicode characters is higher, it will return the difference between the size of the first and second _String_ values if and only if the _String_ values are identical except the excess Unicode values.
            - Example: 'idkmmm' and 'idk', 'idkmmm' has 3 more values than 'idk', so it returns 3.
        - Negative values indicate that the second _String_ value is greater than the first _String_ value, either in Unicode value or number of Unicode characters.
            - If the Unicode value is higher, the difference between it and the corresponding Unicode character at the same index in the first _String_ value is given.
                - Example; 'A' and 'a', 'A' is lower than 'a' by 32, so it returns -32
            - If the number of Unicode characters is higher, it will return the difference between the size of the first and second _String_ value if and only if the Strings are identical except the excess Unicode values.
                - Example; 'lumbago' and 'lumbagooo', 'lumbago' has 2 less values than 'lumbagooo', so it returns -2
        - This method runs through the _String_ values from left to right, and any values _String_ values after the first mismatch is discarded.
            - Example; 'lumbago' and 'idkman', the first letters are compared, 'l' and 'i' while the others are ignored.
    - Syntax:
        ```
        <string1>.compareTo(<string2>);
        ```
    - Example:
        ```
        "lumbago".compareTo(idkman); // 3
        ```
- _.compareToIgnoreCase()_
    - Definition:
        - The same method as the _.compareTo()_ method, comparing two _String_ values lexicographically, the only difference is that this method ignores case-sensitive differences.
        - i.e. it does not take into consideration if both values differ in casing or not.
    - Syntax:
        ```
        <string1>.compareToIgnoreCase(<string2>);
        ```
    - Example:
        ```
        "Hello".compareToIgnoreCase("hello"); // 0
        ```
- _.concat()_
    - Definition:
        - Used to concatenate _String_ values together, an alternative to the _+_ operator returning a combined _String_ value.
    - Syntax:
        ```
        <string1>.concat(<string2>);
        ```
    - Example:
        ```
        "idk".concat("man"); // "idkman"
        ```
- _.contains()_
    - Definition:
        - Queries if the _String_ value contains a specific sequence of characters.
        - Returns a _true_ if the value is present, returns a _false_ if not.
    - Syntax:
        ```
        <string>.contains(<charSequence>);
        ```
    - Example:
        ```
        "lumbago".contains("bag"); // true
        ```
- _.contentEquals()_
    - Definition:
        - Compares a _String_ value to a _StringBuffer_ or a _CharSequence_ object, similar to the _.equals()_ method.
    - Syntax:
        ```
        <string>.contentEquals(<stringBuffer>);
        // or
        <string>.contentEquals(<charSequence>);
        ```
    - Example:
        ```
        "Hello World".contentEquals("Hello World"); // true
        ```
- _.copyValueOf()_
    - Definition:
        - Returns a _String_ value from an array of characters.
        - i.e. turns a specific portion of a _char[]_ into a _String_ value.
    - Note:
        - This method requires a start index and a end index.
        - The end index is exclusive, and the start index is inclusive.
    - Syntax:
        ```
        <string>.copyValueOf(<char[]>), <startIndex>, <endIndex>;
        ```
    - Example:
        ```
        char[] charArray = {65, 66, 67, 68};                     // {'A', 'B', 'C', 'D'}
        String myString = myString.copyValueOf(charArray, 0, 4); // "ABCD"
        ```
- _.endsWith()_
    - Definition:
        - Queries if a given _String_ value ends with a certain sequence of characters.
        - Returning _true_ if the _String_ value ends with the given characters, returns _false_ if not.
    - Syntax:
        ```
        <string1>.endsWith(<string2>);
        ```
    - Example:
        ```
        "idkman".endsWith("man"); // true
        ```
- _.equals()_
    - Definition:
        - Compares two _String_ values and returns _true_ if both values are the same, returns _false_ if otherwise.
    - Note:
        - Unlike the _.contentEquals()_ method, this method strictly requires only _String_ values.
    - Syntax:
        ```
        <string1>.equals(<string2>);
        ```
    - Example:
        ```
        "idk".equals("idk"); // true
        ```
- _.equalsIgnoreCase()_
    - Definition:
        - Similar to the _.equals()_ method, only that this method ignores case-sensitive _String_ values.
        - i.e. does not consider UpperCase and lowercase characters.
    - Syntax:
        ```
        <string1>.equalsIgnoreCase(<string2>);
        ```
    - Example:
        ```
        "yippee".equalsIgnoreCase("YIPPEE"); // true
        ```
- _.format()_
    - Definition:
        - Similar to the _.printf()_ method, but instead of printing, it returns a _String_ value.
        - Returns a formatted _String_ value.
    - Note:
        - The first argument of this method must be a _String_ value of format specifiers.
    - Syntax:
        ```
        String.format(<formatSpecifier>, <string>);
        ```
    - Example:
        ```
        String.format("%d %s", 10, "ten"); // "10 ten"
        ```
- _.getBytes()_
    - Definition:
	    - Converts a _String_ value into an array of _bytes_.
	    - Returns a _bytes[]_ value.
    - Syntax:
        ```
        <string>.getBytes()
        ```
    - Example:
		```
		"ABCD".getBytes(); // {65, 66, 67, 68}
		```
- _.getChars()_
    - Definition:
        - Copies a part of a _String_ value into a _char_ array, returning a _char[]_ value.
    - Note:
        - This method requires a start and end index.
            - The end index is exclusive.
            - Start index is inclusive.
        - This method also requires a position index.
            - Dictates where to start to write the copied characters, and this value is inclusive.
    - Syntax:
        ```
        <string>.getChars(<startIndex>, <endIndex>, <charArray>, <position>);
        ```
    - Example:
        ```
        char[] maybe = {'l', 'u', 'm', 'b', 'a', 'g', 'o'};
        "idkman".getChars(3, 6, maybe, 4);                  // lumbman
        ```
- _.hashCode()_
    - Definition:
        - Returns the hash code of a _String_ value.
    - Formula:
        $s[0]*31^(n-1) + s[1]*31^(n-2) + ... + s[n-1]$
        - Where:
            - s[i] is the i^th character of the string.
            - n is the length of the string.
            - ^ indicates exponentiation.
    - Syntax:
        ```
        <string>.hashCode();
        ```
    - Example:
        ```
        "idkman".hashCode(); // -1193258838
        ```
- _.intern()_
    - Definition:
        - Returns a canonical representation of a _String_ object.
        - A reference of that _String_ value in the String Pool.
    - Note:
        - If that _String_ is not present, then it adds it and returns that address.
        - If it is, then it returns that address.
    - Syntax:
        ```
        <string>.intern()
        ```
    - Example:
        ```
        "idkman".intern(); // memory address of "idkman" from the String Pool
        ```
- _.indexOf()_
    - Definition:
        - Finds the index of the first occurrence of a specified substring in a _String_ value, starting from the start of the _String_ value.
        - Returns an _int_ value denoting the starting index of the located value
    - Note:
        - A substring is a required argument, which can be a _String_ or _char_ value.
        - It also takes an optional second argument, a starting index to for the method to start the search–this index is inclusive and in _.indexOf()_, the index moves to the right.
    - Syntax:
        ```
        <string>.indexOf(<substring>, <startIndex>);
        // or
        <string>.indexOf(<substring>);
        ```
    - Example:
        ```
        "Hello World".indexOf('o'); // 4
        ```
- _.isEmpty()_
    - Definition:
        - Queries if the _String_ value is empty or not.
    - Note:
        - Whitespaces are not empty space.
        - This method returns a boolean value.
        - Returns a true if the String is empty, returns false if not.
    - Syntax:
        ```
        <string>.isEmpty();
        ```
    - Example:
        ```
        "idkman".isEmpty(); // false
        ```
- _.join()_
    - Definition:
        - Joins two or more _CharSequence_ or _String_ elements into one single _String_ value, uses a separator to separate the joined _String_ values.
        - Returns a _String_ value consisting of _String_ values joined and separated by a separator.
    - Syntax:
        ```
        String.join(<separator>, <charSequence>);
        // or 
        String.join(<separator>, <iterable>);
        ```
    - Example:
        ```
        String.join(" ", "idkman", "lumbago"); // "idkman lumbago"
        ```
- _.lastIndexOf()_
    - Definition:
        - Finds the index of the first occurrence of a specified substring in a _String_ value, starting from the end of the _String_ value.
        - Returns an _int_ value denoting the starting index of the located value.
    - Note:
        - A substring is a required argument, which can be a _String_ or _char_ value
        - It also takes an optional second argument, a starting index to for the method to start the search–this index is inclusive. 
        - In _.lastIndexOf()_, the index moves to the left.
    - Syntax:
        ```
        <string>.lastIndexOf(<substring>, <startIndex>);
        // or
        <string>.lastIndexOf(<substring>);
        ```
    - Example:
        ```
        "Hello World".lastIndexOf('o'); // 7
        ```
- _.length()_
    - Definition:
        - Queries the length of a _String_ object.
        - Returns an _int_ value, coinciding with the size of a _String_ value.
    - Syntax:
        ```
        <string>.length();
        ```
    - Example:
        ```
        "idkman".length(); // 6
        ```
- _.matches()_
    - Definition:
        - Compares a _String_ to a regular expression, requiring a regex value as an argument.
        - Results into a boolean which returns a _true_ if the _String_ value matches the regex value, returns _false_ if not.
    - Example:
        ```
        "idkman".matches("idkman|lumbago"); // true
        ```
- _.offsetByCodePoints()_
    - Definition:
        - Returns an index of a _String_ value which has bee offset by a specified number of code points.
        - Emojis and other special characters require two characters in memory.
    - Note:
        - This method requires a starting index and an offset index.
        - The starting index dictates what index of a _String_ value to start reading.
        - The offset index dictates the number of charactes to offset by, skipping characters which take up two character slots.
        - Some code points require two characters in memory to store, needing to offset the index to read the correct index.
    - Syntax:
        ```
        <string>.offsetByCodePoints(<index>, <offset>);
        ```
    - Example:
        ```
        "idk😭man".offsetByCodePoints(2, 2); // 3
                                                // starts at index 2, 'k'
                                                // offset by 2 characters
                                                // since 😭 is an emoji, it takes two slots
                                                // 'm' is a normal character, taking one slot
                                                // 2 + 1 = 3
        ```
- _.regionMatches()_
    - Definition:
        - Compares two regions of two _String_ values if they match, requiring the starting index of both regions of the two _String_ values.
        - the first index being the starting index of the first _String_, and the second being the starting index of the second _String_.
        - Results into a boolean value that returns a _true_ if the specified regions match, returns _false_ if not.
    - Note:
        - This method has an optional boolean value, toggling case-sensitive mode or not.
        - Requires a length value, indicating the length of the region to compare.
    - Syntax:
        ```
        <string1>.regionMatches(<boolean>, <string1Index>, <string2>, <string2Value>, <length>);
        // or
        <string1>.regionMatches(<string1Index>, <string2>, <string2Index>, <length>);
        ```
    - Example:
        ```
        "idkman".regionMatches(4, "lumbago", 4, 1); // true
                                                    // String region a = "a"
                                                    // String region b = "a"
        ```
- _.replace()_
    - Definition:
        - This method replaces all occurrences of a specified _char_ value in a _String_ value, uses a _char_ value as a search value.
        - Returns a _String_ value wherein the replaced characters are present.
    - Note:
        - A _char_ value for both a search and replacement value is required.
    - Syntax:
        ```
        <string>.replace(<search>, <replacement>);
        ```
    - Example:
        ```
        "idkman".replace('d', (char) 0); // "ikman"
        ```
- _.replaceAll()_
    - Definition:
        - Replaces all occurrences of a specified substring in a _String_ value, uses a regular expression as a search value.
        - Returns a _String_ value wherein the replaced substrings are present.
    - Note:
        - A regex value and a replacement _String_ value is required.
    - Syntax:
        ```
        <string>.replaceAll(<regex>, <replacement>);
        ```
    - Example:
        ```
        "idkman".replaceAll("i|a", "o"); / "odkman";
        ```
- _.replaceFirst()_
    - Definition:
        - Replaces the first occurrence of a specified substring in a _String_ value, using a regular expression as a search value.
        - Returns a _String_ value wherein the replaced substring is present.
    - Note
        - A regex value and a replacement _String_ value is required.
    - Syntax:
        ```
        <string>.replaceFirst(<regex>, <replacement>);
        ```
    - Example:
        ```
        "idkman".replaceFirst("idk", "ik"); // "ikman"
        ```
- _.split()_
    - Definition:
        - Splits the _String_ value into an array of substrings, using a regular expression as the separator.
        - Returns a _String[]_ value.
    - Note:
        - A regex value is required. returning the remainder of the _String_ value into the end of the array.
        - This method has an optional second argument, an _int_ value representing the limit to how many splits are done and the remaining string that is not split is stored at the end of the array.
    - Syntax:
        ```
        <string>.split(<regex>, <limit>);
        ```
    - Example:
        ```
        "idkman".split("k"); {"id", "man"}
        ```
- _.startsWith()_
    - Definition:
        - Queries if a given _String_ value starts with a certain sequence of characters.
        - Returns _true_ if the _String_ value starts with the given characters, and returns _false_ if not.
    - Syntax:
        ```
        <string1>.startsWith(<string2>)
        ```
    - Example:
        ```
        "idkman".startsWith("idk"); // true
        ```
- _.subSequence()_
    - Definition:
        - Returns a _CharSequence_ object from a _String_ value.
    - Note:
        - Requires both a start index and end index.
        - Do note that the end index is exclusive, start index is inclusive.
    - Syntax:
        ```
        <string>.subSequence(<startIndex>, <endIndex>);
        ```
    - Example:
        ```
        "idkman".subSequence(0, 3);
        ```
- _.substring()_
    - Definition:
        - Returns a substring from a _String_ value.
    - Note:
        - Requires a start index.
        - The end index is optional but if not present, returning a substring from the starting index until the end of the String.
        - The end index is exclusive, and start value if inclusive.
    - Syntax:
        ```
        <string>.substring(<startIndex>, <endIndex>);
        ```
    - Example:
        ```
        "idkman".substring(3, 6); // "man"
        ```
- _.toCharArray()_
    - Definition:
        - Converts a _String_ value into a _char_ array, returning a _char[]_ value.
    - Syntax:
        ```
        <string>.toCharArray();
        ```
    - Example:
        ```
        "idkman".toCharArray(); // {'i', 'd', 'k', 'm', 'a', 'n'}
        ```
- _.toLowerCase()_
    - Definition:
        - Converts a _String_ value into its lowercase variants.
        - Returns a _String_ value of lowercase characters.
    - Syntax:
        ```
        <string>.toLowerCase();
        ```
    - Example:
        ```
        "LUMBAGO".toLowerCase(); // "lumbago"
        ```
- _.toString()_
    - Definition:
        - Used to allow code that is treating the _String_ value as a more generalized object, in order to know its _String_ value without casting it to _String_ type.
        - Returns a _String_ value into itself.
    - Syntax:
        ```
        <string>.toString();
        ```
    - Example:
        ```
        "idkman".toString(); // "idkman"
        ```
- _.toUpperCase()_
    - Definition:
        - Converts a _String_ value into its UpperCase variants, returns a _String_ value of UpperCase characters.
    - Syntax:
        ```
        <string>.toUpperCase();
        ```
    - Example:
        ```
        "idkman".toUpperCase(); // "IDKMAN"
        ```
- _.trim()_
    - Definition
        - Removes whitespace from the start and end of a _String_ value, returning a _String_ value with the removed whitespace.
    - Syntax:
        ```
        <string>.trim()
        ```
    - Example:
        ```
        "   idkman   ".trim(); // "idkman"
        ```
- _.valueOf()_
    - Definition:
        - Converts non-_String_ values into a _String_ representation, returning a _String_ value.
    - Syntax:
        ```
        String.valueOf(<value>);
        ```
    - Example:
        ```
        String.valueOf(100); // "100"
        ```
### Math class methods
- _.abs()_
    - Definition:
        - Finds the absolute value of a given number.
        - i.e. converts the number into a positive number.
        - Returns a positive _double_, _float_, _int_ or _long_ value.
    - Syntax:
        ```
        Math.abs(x);
        ```
    - Example:
        ```
        Math.abs(-10); // 10
        ```
- _.addExact()_
    - Definition:
        - Adds two value, returning a _long_ or an _int_ value.
    - Note:
        - This method throws a _ArithmeticException_ if the sum causes an overflow.
    - Syntax:
        ```
        Math.addExact(x, y);
        ```
    - Example:
        ```
        Math.addExact(1, 1); // 2
        ```
- _.cbrt()_
    - Definition:
        - Performs a cube root operation, returning a _double_ value.
    - Syntax:
        ```
        Math.cbrt(x);
        ```
    - Example:
        ```
        Math.cbrt(27); // 3
        ```
- _.ceil()_
    - Definition:
        - Rounds a number to the nearest next integer, returning a _double_ value.
    - Syntax:
        ```
        Math.ceil(x);
        ```
    - Example:
        ```
        Math.ceil(3.14); // 4.0
        ```
- _.copySign()_
    - Definition:
        - Copies the sign of the second argument and places it on the first, returning _double_ or a _float_ value.
    - Syntax:
        ```
        Math.copySign(x, y);
        ```
    - Example:
        ```
        Math.copySign(-1, 4); // 1
        ```
- _.decrementExact()_
    - Definition:
        - Returns exactly one integer less than the argument
    - Note:
        - This method returns an _long_ or an _int_ value and throws an _ArithmeticException_ if an overflow occurs.
    - Syntax:
        ```
        Math.decrementExact(x);
        ```
    - Example:
        ```
        Math.decrementExact(1); // 0
        ```
- _.floor()_
    - Definition:
        - Rounds a number to the nearest preceding integer.
    - Syntax:
        ```
        Math.floor(x);
        ```
    - Example:
        ```
        Math.floor(2.72); // 2.0
        ```
- _.floorDiv()_
    - Definition:
        - Performs a division operation between two arguments, and then rounds the quotient down.
        - This method returns a _long_ or an _int_ value.
    - Syntax:
        ```
        Math.floorDiv(x, y);
        ```
    - Example:
        ```
        Math.floorDiv(10, 3); // 3
        ```
- _.floorMod()_
    - Definition:
        - Performs a division operation between two arguments, and then returns the modulo of the remainder rounded up.
        - This method returns a _long_ or an _int_ value.
    - Syntax:
        ```
        Math.floorMod(x, y);
        ```
    - Example:
        ```
        Math.floorMod(10, 3); // 1
        ```
- _.incrementExact()_
    - Definition:
        - Returns exactly one integer more than the argument.
    - Note:
        - This method returns a _long_ or an _int_ value, throws an _ArithmeticException_ if an overflow occurs.
    - Syntax:
        ```
        Math.incrementExact(x);
        ```
    - Example:
        ```
        Math.incrementExact(1); // 2 
        ```
- _.max()_
    - Definition:
        - Queries the highest value between two values, returning either a _double_, _float_, _int_, or _long_ value.
    - Syntax:
        ```
        Math.max(x, y);
        ```
    - Example:
        ```
        Math.max(9, 5); // 9
        ```
- _.min()_
    - Definition:
        - Queries the lowest value between two values, returning either a _double_, _float_, _int_ or _long_ value.
    - Syntax:
        ```
        Math.min(x, y);
        ```
    - Example:
        ```
        Math.min(9, 5); // 5
        ```
- _.multipleExact()_
    - Definition:
        - Returns the exact product between two arguments.
    - Note:
        - This method returns a _long_ or an _int_ value, and throws an _ArithmeticException_ if an overflow occurs.
    - Syntax:
        ```
        Math.multiplyExact(x, y);
        ```
    - Example:
        ```
        Math.multiplyExact(1, 1); // 1
        ```
- _.negateExact()_
    - Definition:
        - Returns the exact number but in the opposite sign (domain).
    - Note:
        - This method returns a _long_ or an _int_ value, and throws an _ArithmeticException_ if an overflow occurs.
    - Syntax:
        ```
        Math.negateExact(x);
        ```
    - Example:
        ```
        Math.negateExact(Integer.MIN_VALUE); -> Error
        ```
- _.nextAfter()_
    - Definition:
        - Finds the next floating point number in the direction of the second argument, returns a _double_ or _float_ value.
    - Syntax:
        ```
        Math.nextAfter(x, y);
        ```
    - Example:
        ```
        Math.nextAfter(1f, 2f); // 1.0000001
        ```
- _.nextDown()_
    - Definition:
        - Finds the next floating point number in the negative direction, returns a _double_ or _float_ value.
    - Syntax:
        ```
        Math.nextDown(x);
        ```
    - Example:
        ```
        Math.nextDown(1); // 0.99999994
        ```
- _.nextUp()_
    - Definition:
        - Finds the next floating point number in the positive direction, returning a _double_ or _float_ number.
    - Syntax:
        ```
        Math.nextUp(x);
        ```
    - Example:
        ```
        Math.nextUp(1); // 1.0000001
        ```
- _.pow()_
    - Definition:
        - Raises a number to a power with the first argument being the base and the second argument being the exponent.
    - Syntax:
        ```
        Math.pow(x, y);
        ```
    - Example:
        ```
        Math.pow(3, 2); // 9
        ```
- _.random()_
    - Definition:
        - Returns a double ranging from 0.0 to 1.0.
    - Note:
        - 0.0 is inclusive, and 1.0 is exclusive.
    - Syntax
        Math.random();
    - Example:
        ```
        Math.random(); // 0.00 to 0.99 
        ```
- _.rint()_
    - Definition:
        - Rounds a number to the nearest integer, returning a _double_ value.
    - Note
        - If the both integers are equally as far (0.5), the method returns the nearest even number.
    - Syntax:
        ```
        Math.rint(x);
        ```
    - Example:
        ```
        Math.rint(1.5); // 2   
        ```
- _.round()_
    - Definition:
        - Rounds a number to the nearest integer.
    - Syntax:
        ```
        Math.round(x);
        ```
    - Example:
        ```
        Math.round(0.6); // 1
        ```
- .scalb()
    - Definition:
        - Performs the mathemetical operation of x\*2^y, with the first argument being the base and the second argument being the exponent of 2.
    - Note:
        - This method returns a _double_ or a _float_ value.
    - Syntax:
        ```
        Math.scalb(x, y);
        ```
    - Example:
        ```
        Math.scalb(3.0, 3.0); // 24.0
        ```
- _.signum()_
    - Definition:
        - Queries the sign of the number.
    - Note:
        - This method returns a _double_ or a _float_ only if:
            - -1 if the number is negative.
            - 1 if the number is positive.
            - 0 if the number is exactly zero.
    - Syntax:
        ```
        Math.signum(x);
        ```
    - Example:
        ```
        Math.signum(10); // 1.0
        ```
- _.sqrt()_
    - Definition:
        - Performs a square root operation.
    - Syntax:
        ```
        Math.sqrt(x);
        ```
    - Example:
        ```
        Math.sqrt(9); // 3
        ```
- _.subtractExact()_
    - Definition:
        - Subtracts two values.
    - Note:
        - This method returns a _long_ or an _int_ value, and throws a _ArithmeticException_ if the difference causes an underflow.
    - Syntax:
        ```
        Math.subtractExact(x, y);
        ```
    - Example:
        ```
        Math.subtractExact(1, 1); // 0
        ```
- _.toIntExact()_
    - Definition:
        - Converts a _long_ value to an _int_ value.
    - Note:
        - This method returns an _int_ value, and throws a _ArithmeticException_ if the result causes an overflow or underflow.
    - Syntax:
        ```
        Math.toIntExact(x);
        ```
    - Example:
        ```
        Math.toIntExact(10L); // 10
        ```
- _.ulp()_
    - Definition:
        - Returns the unit of least precision of a number, with larger numbers having lower precision.
    - Note:
        - This method returns a _double_ or _long_ value, and doubles are more precise than floats.
    - Syntax:
        ```
        Math.ulp(x);
        ```
    - Example:
        ```
        Math.ulp(1); // 2.220446049250313E-16~
        ```

## User-defined methods
- Definition
	- Paves the way for the creation of custom methods.
	- User-defined methods are designed by the programmer.
- Declaration and definition
	- Methods are made to either have a return type or not.
	- No return type:
	    - Syntax:
	        ```
	        <staticOrDefault> void <methodName>() {
	            <statements>
	        }
	        ```
	    - Example:
	        ```
	        static void greeterMethod() {
	            System.out.print("Hello");
	        }
	        ```
	- With return type:
	    - Note:
	        - When a return types is declared, the method must return a value, a compilation error occurs when there is no return value and the return value must be the same type as the return type declared.
	        - The return type can be any of the primitive data types, including arrays.
	        - Any code that is declared after the return value won't be run, once the program reaches a return value, it will jump back to the main program and ignoring any code after it.
	    - Syntax:
	        ```
	        <staticOrDefault> <returnType> <methodName>() {
	            <statements>
	            return <value>;
	        }
	        ```
	    - Example:
	        ```
	        static String idkman() {
	            return "lumbago";
	        }
	        ```

- Methods with parameters
	- Definition:
	    - Methods that requires an input of data.
	- Note:
	    - The variable that is declared in the parameter is a temporary variable.
	    - It disappears after the method is finished.
	- Syntax:
	    ```
	    <staticOrDefault> <returnType> <methodName>(<parameters>) {
	        <statements>
	        <returnValueIfAny>
	    }
	    ```
	- Example:
	    ```
	    void myMethod(int x) {
	        return x;
	    }
	    ```
	- Multiple parameters:
	    - Definition:
	        - It is possible to declare multiple parameters.
	    - Syntax:
	        ```
	        void lumbago(float yes, char no) {
	            System.out.print("maybe");
	        }
	        ```

- Access and method calls
	- Definition:
	    - Methods are accessed using the method name followed by parentheses _()_.
	- Syntax:
	    ```
	    <methodName>();
	    ```
	- Example:
	    ```
	    // inside main()
	    idkman();
		```
	- Method calls with arguments
		- Definition:
		    - Variables and values are able to be passed as arguments.
		    - If a method needs certain parameters, that is called "argument".
		    - Calling methods with parameters requires the corresponding arguments.
		- Syntax:
		    ```
		    <methodName>(<arguments>);
		    ```
		- Example:
		    ```
		    myMethod(19);
		    ```
	- Multiple arguments
	    - Definition:
	        - When there are multiple arguments needed. the order of parameters matter.
	        - If the order of arguments doesn't match the order of parameters, an error occurs.
	    - Example:
	        ```
	        // assuming myMethod(int x, float y)
	        int a = 10;
	        float b = .13;
	        myMethod(a, b);
	        myMethod(b, a); -> Error
	        ```

- Method Overloading
	- Definition:
	    - Multiple methods can have the same name if they have different return types or parameters.
	    - It is also a form of Polymorphism.
	- Syntax:
	    ```
	    <returnType1> <methodName>(<parametersIfAny>) {
	        <arguments>
	    }
	    <returnType2> <methodName>(<parametersIfAny>) {
	        <arguments>
	    }
	    ```
	- Example:
	    ```
	    void idkman(String world) {
	        System.out.print("Hello" + world);
	    }    
	    int idkman(int man) {
	        return mam;
	    }
	    // inside main()
	    // calling the overloaded method
	    idkman("Hello"); // valid
	    idkman(10);      // valid
		```

- Recursions
	- Definition:
		- It is the act of a method calling upon itself.
		- It is generally recommended to add a halting condition otherwise, it will go into an infinite loop or JVM will return recursion limit error.
	- Example:
		```
		static int factorial(int num) {
			if(num > 0) {
				return num * factorial(num -1);
			} else {
				return num;    
			}
		}
		```