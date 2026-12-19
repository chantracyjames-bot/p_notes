### < [Back](java.md)
# Iteratives
---
## Definition
- Commonly called as loops, running a code block until a certain condition is met.
- May it be until the loop counter reaches a certain number, the condition becomes _false_, etc.
- Uses a boolean value to dictate if the loop runs or stops, using loop counter values other than whole numbers will cause errors.
## Loop keywords
- _break_
    - The _break_ keyword is used to stop loops, breaking a loop means ending it prematurely.
- _continue_ 
    - The _continue_ keyword is used to skip the current iteration, using it will end the current iteration and move on to the next.
## Types of loops:
- _while_ loop
    - Definition:
        - Runs a loop while the condition is _true_.
    - Note:
        - If the initial condition is _false_, the loop never runs.
    - Syntax:
        ```
        while (<condition>) {
            <statements>
        }
        ```
    - Example:
        ```
        while (10 > 11) {
            System.out.print("lumbago");
        }
        ```
- _do_-_while_ loops
    - It is a variant of the _while_ loop.
    - Unlike _while_ loop, this loop runs the block of code first before checking the condition.
    - Stops when the condition becomes _false_.
    - Note:
        - It always runs the statements once 
    - Syntax:
        ```
        do {
            <statements>
        } while (<condition>)
        ```
    - Example:
        ```
        do {
            System.out.print("idkman");
        } while (29 < 1);
        ```
- _for_ loops
    - Definition:
        - It is an extensive type of loop, running a loop while the condition is _true_.
        - Takes in three statements:
            - Statement 1:
                - Executed before the code block.
                - Usually is reserved for initializing the loop counter (or variable).
            - Statement 2:
                - Represents the condition of the loop.
                - Usually is reserve for conditional operations.
            - Statement 3:
                - Executed after the code block.
                - Usually is reserved to increment or decrement the loop counter (or variable).
    - Note:
        - If the initial condition is _false_, the loop never runs
    - Syntax:
        ```
        for(<statement1>; <statement2>; <statement3>) {
            <statement>
        }
        ```
    - Example:
        ```
        for(int i = 0; i < 10; i++) {
            System.out.print("yes");
        }
        ```
- _for each_ loop
    - Definition:
        - A variant of the _for_ loop, used to loop through iterables.
        - i.e. iterating through arrays.
    - Note:
        - The loop variable type must match the iterable type.
    - Syntax:
        ```
        for(<dataType> <loopVariableName> : <iterable>) {
            <statement>
        }
        ```
    - Example:
		```
        float myFloat[] = {3.13, 4.19, 5.15, 6.18};
        for(float myNum : myFloat) {
            System.out.print("no");
        }
		```
## Iterators
- Definition:
    - Are objects that can be used to loop through collections, mainly collection type objects like _ArrayLists_, _HashSets_, etc.
    - The term comes from "iterating" which is a technical from of looping.

- Declaration and Initialization
    - Before an _Iterator_ object is declared, it must first be imported, it is imported from the _java.util.Iterator_ package.
        - Syntax:
            ```
            import java.util.Iterator;
            ```
    - After being imported an _Iterator_ object must be tied to a collection, calling that collection's iterator method.
        - Syntax:
            ```
            Iterator<object> <iteratorObject> = <colletionObject>.iterator();
            ````
        - Example:
            ```
            Iterator<String> myIterator = myArrayList.iterator();
            ```
        - It is possible to declare an _Iterator_ variable using the _var_ keyword.
            - Syntax:
                ```
                var <mapObject> = <collectionObject>.iterator();
                ```
            - Example:
                ```
                var myIterator = myArrayList.iterator();
                ```

- Access and Iteration
    - Definition:
        - An iterator can be "advanced" using a few methods.
        - The _.hasNext()_ method returns a boolean if the object being iterated has a succeeding value, indicating whether or not the object's elements are exhausted or not.
        - Syntax:
            ```
            <iteratorObject>.hasNext();
            ```
        - Example:
            ```
            myIterator.hasNext();
            ```
    - Advancing the iterator is done through the _.next()_ method.
        - Note:
            - An Exception will be thrown if the iterator goes out of bounds, similar to the _IndexOutOfBoundsException_.
        - Syntax:
            ```
            <iteratorObject>.next();
            ```
        - Example:
            ```
            myIterator.next();
            ```
    - An _Iterator_ can remove elements form a collection, it is done through the _.remove()_ method which is typically done while inside a loop.
        - Note:
            - It is recommended to remove items using a while loop with the _.next()_ method.
            - Removing items when in a _for_ loop or a _for_-_each_ loop will not work correctly, due to the size of the collection changing when removing items.
        - Syntax:
            ```
            <iteratorObject>.remove();
            ```
        - Example:
            ```
            myIterator.remove();
            ```