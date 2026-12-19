### < [Back](java.md)
# Time and Date
---
### Definition
- While java does not have a built-in class for date and time, it is available through the _java.time_ package, imported either as a single class or the whole package.
- It is used to work with the date and time.
    - _java.time_ classes
        - _LocalDate_
            - Represents a date.
            - year, month, day
            - yyyy-MM-dd
        - _LocalTime_
            - Represents time.
            - hour, minute, second, nanoseconds
            - HH-mm-ss-ns
        - _LocalDateTime_
            - Represents both a date and time.
            - yyyy-MM-dd-HH-mm-ss-ns
        - _DateTimeFormatter_
            - Formatter for displaying and parsing date-time objects.
### LocalDate
- Definition
    - To display the current date, it is done by importing the _LocalDate_ class from the _java.time_ package, using the _.now()_ method will return the current date.
- Example:
    ```
    // inside main()
    LocalDate myObj = LocalDate.now();
    myObj;                             // current date
    ```
### LocalTime
- Definition:
    - To display the current time, it is done by importing the _LocalTime_ class from the _java.time_ package, using the _.now()_ method will return the current date.
- Example:
    ```
    // inside main()
    LocalTime myObj = LocalTime.now();
    myObj                              // current time
    ```
### LocalDateTime
- Definition:
    - To display both the current date and time, it is done by importing the _LocalDateTime_ class from the _java.time_ package, using the _.now()_ method will return the current date and time.
- Example:
    ```
    // inside main()
    LocalDateTime myObj = LocalDateTime.now();
    myObj;                                     // current date and time
    ```
### DateTimeFormatter
- Definition:
    - To format date and time, it is done by importing the _DateTimeFormatter_ class from _java.time_ package, using the _.ofPattern()_ method will format the given date and time into a format.
    - Sample formats:
        - yyyy-MM-dd
        - dd/MM/yyyy
        - dd-MMM-yyyy
        - E, MMMM dd yyyy
- Example:
    ```
    LocalDateTime myObj = LocalDateTime.now();                                       // returns the current date time
    DateTimeFormatter myFormat = DateTimeFormatter.ofPattern("dd-MM-yyyy HH:mm:ss"); // calls the .ofPattern() method
                                                                                     // uses the dd-MM-yyyy date format
                                                                                            // uses the HH:mm:ss time format
                                                                                        
                                                                                            // removes the T and nanoseconds from the original format
            String formattedStuff = myObj.format(formatObj);                                // uses the LocalDateTime to convert the date time to a readable format
            formattedStuff;                                                                 // 16-06-2026 12:57:39
    ```