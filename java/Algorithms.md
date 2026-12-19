### < [Back](java.md)
# Algorithms
---
- Definition:
    - Are used to solve problems related to sorting, searching, or manipulating data structures.
- Types of Algorithms:
    - Searching Algorithms
        - These types of algorithms are used to find certain elements inside a collection.
        - A well-known searching algorithm is called "Binary Search".
    - Sorting Algorithm
        - These types of algorithms are uses to sort collections.
        - It depends on what order the resulting collection becomes, a common order type is natural order.
    - Iteration
        - Is also another type of algorithm, used to loop through elements.
        - refer to Iteratives.md for more information about Iteratives.
## Java Algorithms
- Definition:
    - Java has various built-in helper methods for searching and sorting through collections.
    - It requires the _Collections_ class to be import first before using any of its methods.
    - Syntax:
        ```
        import java.util.Collections;
        ```
### Searching
- Binary Search
    - Definition:
        - A commonly used searching algorithm.
        - It is used through the _.binarySearch()_ method inside the _Collections_ class, returning the index of the element if found.
    - Note:
        - The collection must be sorted first.
    - Syntax:
        ```
        Collections.binarySearch(<collection.Object>, <element>) 
        ```
- Maximum and Minimum Search
    - Definition:
        - It is used to find the maximum and minimum values of a collection.
        - Used through the _.max()_ and _.min()_ methods of the _Collections_ class, respectively.
    - Syntax:
        ```
        Collections.min(<collectionObject>);
        // or
        Collections.max(<collectionObject>);
        ```
- Frequency Search
    - Definition:
        - It is used to query a collection about the number of times an element appears.
        - Used through the _.frequency()_ method of the _Collections_ class.
    - Syntax
        ```
        Collections.frequency(<collectionObject>, <element>);
        ```
- Disjoint Search
    - Definition:
        - It compares two collections is they have no elements in common, returning a boolean value.
        - Returns _true_ if there are no common elements between the two collections, and returns _false_ if there are.
    - Syntax:
        ```
        Collections.disjoint(<collectionObject1>, <collectionObject2>);
        ```

### Sorting
- Natural Order
    - Definition:
        - It a common type of sorting algorithm, it sorts items alphanumerically.
        - Sorting order:
            - 0-9, then
            - A-Z, and
            - a-z
        - It can be used through the _.sort()_ method inside the _Collections_ class, sorting the items through natural order.
    - syntax:
        ```
        Collections.sort(<collectionObject>);
        ```
- Reverse Order
    - Definition:
        - Reverses the current order of a collection, used through the _.reverse()_ method inside the _Collections_ class.
    - Note:        
        - There is another method, _.reverseOrder()_ that is able to be used inside the _.sort()_ method, reversing the order of the data structure.
    - Syntax:
        ```
        Collections.reverse(<collectionObject>);
        // or
        Collections.sort(<collectionObject>, Collections.reverseOrder());
        ```
- Random Order
    - Definition:
        - Randomly shuffles the elements around in a collection, used through the _.shuffle()_ method from the _Collections_ class.
    - Syntax:
        ```
        Collections.shuffle(<collectionObject>);
        ```
- Swap Order
    - Definition:
        - Swaps two elements inside a collection, used through the _.swap()_ method from the _Collections_ class.
    - Syntax:
        ```
        Collections.swap(<collectionObject>, <index1>, <index2>);
        ```
