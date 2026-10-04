### < [Back](csharp.md)
# C# Variables
---
- Definition:
	- Variables are used like containers, used for storing data values.
- Declaration and Initialization:
    - Definition:
        - To declare a variable, the data type and the name of the variable is required. Refer to DataTypes.md for more information about data types in C#.
        - Rules for variable declaration:
            - Variables must have a name
                - It is not possible to declare a variable without a name, trying to do so results in an error.
                - Example:
                    ```
                    stringcon = "test"; -> Error
                    ```
            - Variable names can use letters, numbers*, underscores *_*.
                - \*Do note that variable names cannot start with a number.
                - Example:
                    ```
                    double 123myNum; -> Error
                    ```
            - Variable names must not contain any special characters.
                - Examples are @, #, %, ~, etc.
            - Variable names must start with either a letter, an underscore _ or a dollar sign $.
            - Variable names cannot use reserved names.
                - Examples are int, float, classes, String, etc.
            - Variable must be declared with a type, as declaring a variable without a data type results in an error.
                - Example:
                    ```
                    myVar = "idk"; -> Error
                    ```
        - Conventions in naming variables
            - In Java, camelCase is the preferred method of naming variables and attributes
                - Example: myVar, floatValue, currentTemperature, etc.
            - Variable names must match their purpose, as it makes reading variable easy to understand.
                - Example: myNum, varSum, etc.
    - Syntax:
        ```
        <dataType> <variableName>;
        ```
    - Example:
        ```
        int myNum;
        float yes;
        String HelloWorld;
        ```

    - It is possible to declare a value alongside the variable.
        - Note that the value to assign to a variable must match the variable type
        - Syntax:
            ```
            <dataType> <variableName> = <value>;
            ```
        - Example:
            ```
            char myChar = 'I';
            ```
    - It is possible to declare more than one variable in a single statement.
        - Note that the it is only possible to declare multiple variables with the same data type.,
        - Syntax:
            ```
            <dataType> <variable1Name>, <variable2Name>, <variable3Name>;
            ```
        - Example:
            ```
            string testString, tryString, yesString;
            ```

    - It is also possible to declare values alongside the variables in a multi-variable declaration.
        - Syntax:
            ```
            <dataType> <variable1Name> = <variable1Value>, <variable2Name> = <variable2Value>;
            ```
        - Example:
            ```
            string myString = "Hello World", myString = "idkman", kjakyuih = "lumbago";
            ```
- Constants (const)
    - Definition:
        - These are variables that is unmodifiable, i.e. the values are stuck or cannot be changed.
        - The variable effectively becomes read-only, similar to the final keyword in Java.
        - Uses the const keyword to be declared.
        - Convention:
            - When naming constant (const) variables, it is recommended to be in SCREAMING_SNAKE_CASE
            - Example:
                ```
                const int NUM1 = 1, NUM2 = 2;
                ```
    - Syntax:
        ```
        const <dataType> <variableName> = <value>;
        ```
    - Example:
        ```
        const char CHAR = 'A';
        ```
    - Note:
        - A value must be declared alongside the final variable.
        - If a const variable is declared without a value, an error occurs
        - example:
            ```
            const int NUM; -> Error
            ```