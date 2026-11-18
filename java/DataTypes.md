### < [Back](java.md)
# Java Data Types
---
- Definition:
    - Java has two types of data types: Primitive and Non-primitive.
    - Primitive data types:
        - _byte_
            - Stores whole numbers ranging from -128 to 127.
            - Example:
                ```
                byte myByte = 127;
                ```
        - _short_
            - Stores whole numbers ranging from -32,768 to 32,767.
            - Example:
                ```
                short myShort = -32768;
                ```
        - _int_
            - Stores whole numbers ranging from -2,147,483,648 to 2,147,483,647.
            - Example:
                ```
                int myInt = 2147483647;
                ```
        - _long_ 
            - Stores whole numbers ranging from -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807.
            - Note:
                - Using this data type requires the _l_ or _L_ suffix to be a valid _long_ value.
            - Example:
                ```
                long myLong = -9223372036854775808L;
                ```
        - _float_
            - Stores 4 bytes of decimals ranging from 6-7 decimal places.
            - Note:
                - Using this data type requires the _f_ or _F_ suffix to be a valid _float_ value.
            - Example:
                ```
                float myFloat = 3.141592f;
                ```
        - _double_
            - Stores 8 bytes of decimals ranging from 15-16 decimal places, decimals are automatically declared as double unless type casted.
            - Note:
                - It is optional to use the _d_ or _D_ suffix unless type casting from a float.
            - Example:
                ```
                double myDouble = 1.23456789101112;
                ```
        - _boolean_
            - Stores a truth value, either a _true_ or _false_ value.
            - Example:
                ```
                boolean myBool = true;
                ```
        - _char_
            - Stores a single character or a Unicode escape sequence.
            - Using this data type requires to be declared in single quotes _' '_.
            - Example:
                ```
                char myChar = 'Y';
                ```

    - Non-primitive data types:
        - _String_
            - Stores an array of characters, and has methods to manipulate text values.
            - Note:
                - Using this data type requires to be declared in double quotes _" "_.
            - Example:
                ```
                String myString = "Hello World";
                ```
        - _Class_
            - Are blueprints for objects, having their own attributes and methods.
            - _String_ is a class, so is _Scanner_, _LocalDate_, _System_, etc.
            - Example:
                ```
                class MyClass {...}
                ```
        - _Interface_
            - Are blueprints for classes, part of the concept of Abstraction.
            - Example:
                ```
                interface MyInterface {...}
                ```
        - _Enum_
            - Stores constant (_final_) attributes and values.
            - Example:
                ```
                enum MyEnum {...}
                ```

    - Other data type concepts:
        - Automatic data type declaration
            - Definition:
                - Leaves it to the compiler to determince the data types or an attribute or variable, uses the _var_ keyword.
                - _var_ only works if the value the variable holds is assigned alongside it.
            - Note:
                - The data type cannot be changed after the compiler determines its type, i.e. _float_ cannot become _int_ after compilation.
            - Example:
                ```
                var myVar = "value"; // becomes a String
                ```
        - Scientific notation (_e_)
            - Definition:
                - Used to write very large or very small numbers, uses the letter _e_ or _E_.
            - Example:
                ```
                double largeNum = 10e10; // same as 10 x 10^10
                // or
                float smallNum = 10e-10f; // same as 10 x 10^-10
                ```
        - Type casting
            - Definition:
                - Data types are able to be converted into another type, either widening casting or narrowing casting.
            - Widening casting
                - Definition:
                - From a smaller type to a larger type, done automatically without data loss
                - _byte_ -> _short_ -> _char_ -> _int_ -> _long_ -> _float_ -> _double_
                - Example:
                    ```
                    byte smallToLargeType = 100;
                    int largerType = smallToLargeType;
                    ```
            - Narrowing casting
                - Definition:
                    - From a larger type to a smaller type, done manually due to possible data loss.
                    - _double_ -> _float_ -> _long_ -> _int_ -> _char_ -> _short_ -> _byte_
                - Example:
                    ```
                    float largeToSmallType = 903.54f;
                    short smallerType = (short) largeToSmallType; // has to be manually type casted using (<dataType>)
                    ```