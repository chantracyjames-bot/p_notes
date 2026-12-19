### < [Back](java.md)
# File Management
---
## File access
- Definition:
    - Accessing files in Java requires the importing of the _java.io.File_ class.
    - Syntax:
        ```
        import java.io.File;
        ```
    - After importing the required class, files are now able to be assigned to variables.
    - Similar to declaring an object of a class.
        - Syntax:
            ```
            File <variableName> = new File(<filename>);
            ```
        - Example:
            ```
            File myFile new File("file.java");
            ```
    - The _File_ class has many methods to use when manipulating file variables.
- Methods:
    - _.canRead()_
        - Definition:
            - Checks whether the file is readable or not, returning a boolean value.
        - Syntax:
            ```
            <fileVariable>.canRead();
            ```
        - Example:
            ```
            myFile.canRead();
            ```
    - _.canWrite()_
        - Definition
            - Checks whether the file can be written to or not, returning a boolean value.
        - Syntax:
            ```
            <fileVariable>.canWrite();
            ```
        - Example:
            ```
            myFile.canWrite();
            ```
    - _.createNewFile()_
        - Definition:
            - Creates a new file and returns a boolean value.
            - Returns a _true_ if the operation was successful or _false_ if it is not.
        - Note:
            - Must be wrapped inside a _try_-_catch_ block, due to it throwing a _IOException_ if an error occurs during the file creation.
        - Syntax:
            ```
            <fileVariable>.createNewFile();
            ```
        - Example:
            ```
            myFile.createNewFile();
            ```
    - _.delete()_
        - Definition:
            - Deletes the file, returns a boolean value if the operation was successful or not.
        - Syntax:
            ```
            <fileVariable>.delete();
            ```
        - Example:
            ```
            myFile.delete();
            ```
    - _.exists()_
        - Definition:
            - Checks if the file exists, returns a boolean value.
        - Syntax:
            ```
            <fileVariable>.exists()
        
            ```
        - Example:
            ```
            myFile.exists();
            ```
    - _.getName()_
        - Definition:
            - Retrieves the name of the file, returning a _String_ value.
        - Syntax:
            ```
            <fileVariable>.getName();
            ```
        - Example:
            ```
            myFile.getName();
            ```
    - _.getAbsolutePath()_
        - Definition:
            - Retrieves the absolute path of the file, returning a _String_ value.
        - Syntax:
            ```
            <fileVariable>.getAbsolutePath();
            ```
        - Example:
            ```
            myFile.getAbsolutePath();
            ```
    - _.length()_
        - Definition:
            - Queries the size of the file in bytes, returning a _long_ value.
        - Syntax:
            ```
            <fileVariable>.length();
            ```
        - Example:
            ```
            myFile.length();
            ```
    - _.list()_
        - Definition:
            - Lists all files in the current directory, returns a _String_ array.
        - Syntax:
            ```
            <dirVariable>.list();
            ```
        - Example:
            ```
            myDir.list();
            ```
    - _.mkdir()_
        - Definition:
            - Creates a new folder, returning a boolean value whether the operation succeeded or not.
        - Syntax:
            ```
            <dirVariable>.mkdir();
            ```
        - Example:
            ```
            myDir.mkdir();
            ```

## File location
- Definition:
    - If the file is in the same folder as the program, it is same to use just the file.
    - Example:
        ```
        // opening a file named "file"
        File myFile = new File("file");
        ```
    - If the file is not in the current folder. it can be accessed in two ways; either relative or absolute.
- Relative path
    - Definition:
        - It is the path that is relative to the current working directory.
        - It is the folder where the program is currently running.
        - On Unix-like systems, it is commonly denoted by "./", or the current working directory (cwd)
    - Example:
        ```
        // a file is inside a folder named "folder" in the same cwd 
        # cwd
        #  |--> MyProgram.java        // current program
        #  \--> folder
        #    \--> MyOtherProgram.java // program trying to be accessed
        // the syntax to open the file would be:
        // Unix-like
        File myFile = new File("./folder/MyOtherProgram.java");

        // Windows
        File myFile = new File(".\\folder\\MyOtherProgram.java");
        ```
    - Explanation
        ```
        -> ./                           // is the current directory
        -> ./folder                     // is a folder inside the current directory
        -> ./folder/MyOtherProgram.java // is the file trying to be accessed inside a folder inside the current directory
        ```
- Absolute path
    - Definition:
        - It is the path that starts from the root of the file system
        - C: for Windows, or any drive letter
        - / for Unix-like systems, used in Linux, macOS, etc.
    - Example:
        ```
        // in Linux, assuming program is at the default Documents folder
        #  /                                                            // root
        #  |--> /home
        #  | |--> /home/user
        #  | | |--> /home/user/Documents
        #  | | | |--> /home/user/Documents/my_program.c
        #  | | | \--> /home/user/Documents/folder
        #  | | |   \--> /home/user/Documents/folder/MyOtherProgram.java // file trying to be accessed
        // the syntax to open the file would be:
        // Linux
        File myFile = new File("/home/user/Documents/folder/MyOtherProgram.java"); 

        // macOS equivalent
        FILE mac_file;
        File myFile = new File("/User/user/Documents/folder/MyOtherProgram.java"); 
        // Windows equivalent
        File myFile = new File("C\\User\\user\\Documents\\folder\\MyOtherProgram.java");
        ```
         
## File manipulation
- Creating new files
    - Definition:
        - It is done through the use of the _.createNewFile()_ method of the _File_ class.
    - Note:
        - The method will return _false_ if the file with the same name is present.
    - Example:
        ```
        // inside main()
        try {                               // it must be inside a try-catch block
            File myFile = new File("file");
            myFile.createNewFile();         // creates a new file
                                            // with the name "file"
        } catch (IOException e) {
            System.out.println!("failed");  // prints an error message if the
                                            // file cannot be created 
        }
        ```
- Deleting files
    - Definition:
        - It is done through the use of the _.delete()_ method of the _File_ class.
    - Note:
        - The _.delete()_ method can also be used to delete folders.
        - Do note that the folder (or directory) must be empty.
        - Example:
            ```
            // inside main()
            File myDir = new File("./folder");
            myDir.delete();
            ```
    - Example:
        ```
        // inside main()
        File myFile = new File("file");
        myFile.delete()
        ```

- Writing to a file
    - Definition:
        - File modification is able to be achieve through the use of the _FileWriter_ class, which is imported from _java.io.FileWriter_ and used for basic text file writing.
        - Syntax:
            ```
            import java.io.FileWriter;
            ```
        - After importing, it is now possible to write into files, through creating an object similar to the _File_ class.
            - Syntax:
                ```
                FileWriter <writerVariable> = new FileWriter(<filename>);
                ```
            - Example:
                ```
                FileWriter myWriter = new FileWriter("file");
                ```
    - Note:
        - The _FileWriter_ class takes in a second argument, dictating if it enters append mode or not.
            - Syntax:
                ```
                FileWriter <writerVariable> = new FileWriter(<filename>, <boolean>);
                ```
            - Example:
                ```
                FileWriter myWriter = new FileWriter("file", true); // turns on append mode
                ```
        - By default, without append mode, _FileWriter_ overwrites the entire file with the _.write()_ method is used.
        - Using append mode, _FileWriter_ will only write to the end of the preexisting file–instead of overwriting it, it adds on to it.
        - _FileWriter_ can also take in a _File_ object as an argument.
            - Syntax:
                ```
                FileWriter <writerVariable> = new FileWriter(<fileVariable>, <boolean>);
                ```
            - Example:
                ```
                FileWriter myWriter = new FileWriter(myVariable, true);
                ```
    - Writing is done through the _.write()_ method
        - Note:
            - After writing, it must be closed using the _.close()_ method.
            - If _FileWriter_ is not set to append mode, it will overwrite the contents of the file–deleting any previous entries.
        - Syntax:
            ```
            <writerVariable>.write(<string>);
            <writerVariable>.close();
            ```
        - Example:
            ```
            myWriter.write("idkman");
            myWriter.close();
            ```

- Reading a file
    - Definition:
        - Reading into a file is done through the _Scanner_ class, imported from _java.util.Scanner_
        - The _Scanner_ class is only used when only dealing with simple text files.
        - The _File_ class must also be present in order for the _Scanner_ class to read the file.
            - Syntax:
                ```
                import java.io.File;
                import java.util.Scanner;
                ```
        - After importing the prerequisite modules, it is now possible to read files but objects of both imported classes must be made.
            - Syntax:
                ```
                File <fileVariable> = new File(<filename>);
                Scanner <readerVariable> = new Scanner(<fileVariable>);
                // or
                File <fileVariable> = new File(<filename>);
                try (Scanner <readerVariable> = new Scanner(<fileVariable>)) {...} // try-with-resources
                ```
            - Example:
                ```
                File myFile = new File("file");
                Scanner myReader = new Scanner(myFile);            // note that Scanner must be closed after use
                // or
                File myFile = new File("file");
                try (Scanner myReader = new Scanner(myFile)) {...} // automatically closes Scanner object after use
                ```
        - The _FileNotFoundException_ class is also imported to handle Exceptions when using the file, found in the _java.io.FileNotFoundException_ package.
            - Syntax:
                ```
                import java.io.FileNotFoundException;
                ```
    - Example:
        ```
        import java.io.File;
        import java.io.FileNotFoundException
        import java.util.Scanner;

        // inside main()
        File myFile = new File("file");

        try (Scanner myReader = new Scanner(myFile)) {
            System.out.println(myReader.nextLine());
        } catch (FileNotFoundException e) {
            System.out.println("idkman"); 
        }
        ```

## I/O Streams
- Definition:
    - Unlike file management through the _File_ class, it is unable to write or read files with out the _FileWriter_ and _Scanner_ class.
    - It can only query if the file exists, query the name or size, or create and delete files.
    - I/O Streams are move advanced than the _File_ class due to it being able to handle both text and binary data, like images, audio, PDFs, etc.
    - Byte Streams; examples are _FileInputStream_ and _FileOutputStream_.
    - Character Streams; examples are _FileReader_, _FileWriter_, _BufferedReader_ and _Bufferedriter_.

- _FileInputStream_
    - Definition:
        - Used to read a file's contents byte by byte.
        - Using the _FileInputStream_ class, it must first be imported, from the _java.io.FileInputStream_ package.
            - Syntax:
                ```
                import java.io.FileInputStream;
                ```
        - Similar to the _File_ class, an object must be created to use the class method.
            - Note:
                - The _FileInputStream_ can also take a _File_ object as an argument.
                - Syntax:
                    ```
                    FileInputStream <inputVariable> = new FileInputStream(<fileVariable>);
                    ```
                - Example:
                    ```
                    FileInputStream myInput = new FileInputStream(myFile);
                    // or
                    try (FileInputStream myInput = new FileInputStream(myFile)) {...}
                    ```
            - Syntax:
                ```
                FileInputStream <inputVariable> = new FileInputStream(<file>);
                ```
            - Example:
                ```
                FileInputStream myInput = new FileInputStream("file");
                // or
                try (FileInputStream myInput = new FileInputStream("file")) {...}
                ```
    - Reading data:
        - Definition:
            - Reading data from any file is done by storing each byte in a variable through the _.read()_ method, and converting that byte into a character by type casting it through _(char)_.
        - Note
            - A value of _-1_ indicates that the variable is at the end of file.
        - Example:
            ```
            try (FileInputStream myInput = new FileInputStream("file")) {
                int i;                                                    // used to store each raw bytes
                while((i = myInput.read()) != -1) {                       // runs it through a loop
                                                                            // storing each consecutive byte to the variable i
                    System.out.print((char) i);                           // prints each byte and casting them as a character                                    
                }
            } catch (IOException e) {
                System.out.println("idkman"); 
            }
            ```

- _FileOutputStream_
    - Definition:
        - Used to write to a file, byte by byte, using the _FileOutputStream_ class, it must first be imported from the _java.io.FileOutputStream_ package.
            - Syntax:
                ```
                import java.io.FileOutputStream;
                ```
        - Similar to the _File_ class, an object must be created to use the class method
            - Syntax:
                ```
                FileOutputStream <outputVariable> = new FileOutputStream(<file>);
                ```
            - Example:
                ```
                FileOutputStream myOutput = new FileOutputStream("file");
                // or
                try (FileOutputStream myOutput = new FileOutputStream("file")) {...}
                ```

        - Note:
            - The _FileOutputStream_ can also take a _File_ object as an argument.
                - Syntax:
                    ```
                    FileOutputStream <outputStream> = new FileOutputStream(<fileVariable>);
                    ```
                - Example:
                    ```
                    FileOutputStream myOutput = new FileOutputStream(myFile);
                    // or
                    try (FileOutputStream myOutput = new FileOutputStream(myFile)) {...}
                    ```
            - Similar to the _FileWriter_ class, _FileOutputStream_ can also take in a second argument, dictating if it enters append mode or not.
            - By default, without append mode, _FileOutputStream_ overwrites the entire file with the _.write()_ method is used.
            - Using append mode, _FileOutputStream_ will only write to the end of the preexisting file, instead of overwriting it, it adds on to it.
                - Syntax:
                    ```
                    FileOutputStream <outputVariable> = new FileOutputStream(<file>, <boolean>);
                    ```
                - Example:
                    ```
                    FileOutputStream myOutput = new FileOutputStream("file", true); // turns on append mode
                    ```
    - Writing data:
        - Definition:
            - Writing data to a file is done through the _.write()_ method.
        - Note:
            - That the output must be binary, as text is not allowed.
        - Example:
            ```
            // uses FileInputStream to copy a file
            try (FileInputStream myInput = new FileInputStream("file");           // uses the FileInputStream class
                FileOutputStream myOutput = new FileOutputStream("otherFile")) { 
                int i;                                                            // used to store each raw bytes
                while ((i = myInput.read()) != -1) {                              // runs reading each byte into a loop
                myOutput.write(i);                                            // each loop, it writes the raw bytes from 
                                                                                // variable i into the output file
                                                                                // writing in binary format
                }     
            } catch (IOException) {
                System.out.println("idkman"); 
            }
            ```

- _BufferedReader_
    - Definition:
        - A faster version of the _Scanner_ class. replacing it due to its faster speeds and less performance overheads.
        - Usually combined with the _FileReader_ class. which handles the opening of files.
        - Using the _BufferedReader_ class, it must first imported, from the _java.io.BufferedReader_ package.
            - Syntax:
                ```
                import java.io.BufferedReader;
                ```
        - Using the _FileWriter_ class as an argument.
            - _BufferedReader_ enables line by line reading at faster speeds than the _Scanner_ class.
            - Syntax:
                ```
                BufferedReader <readerVariable> = new BufferedReader(new FileReader(<filename>));
                // or 
                BufferedReader <readerVariable> = new BufferedReader(new FileReader(<fileVariable>));
                ```
            - Example:
                ```
                try (BufferedReader myReader = new BufferedReader(new FileReader("file"))) {...}
                ```
    - Reading data:
        - Definition:
            - Reading text line by line is done through the _.readLine()_ method, with a similar syntax to the _Scanner_ class.
        - Example:
            ```
            try (BufferedReader myReader = new BufferedReader(new FileReader("file"))) {
                String line;                                                             // used to store each line
                while((line = myReader.readLine()) != null) {                            // loops through each line in the file
                                                                                            // assigning each line to the line variable
                                                                                            // stops when the loop reaches the end of the file, indicated by null
                    System.out.println(line);                                            // prints each line
                }
            } catch (IOException e) {
                System.out.println("idkman"); 
            }
            ```

- _BufferedWriter_
    - Definition:
        - An advanced version of the _FileWriter_ class, being able to handle large text at the same time.
        - Usually combined with the _FileWriter_ class, which handles the writing to files.
        - Using the _BufferedWriter_ class, it must first be imported, from the _java.io.BufferedWriter_ package.
            - Syntax:
                ```
                import java.io.BufferedWriter;
                ```
        - Using the _FileWriter_ class as an argument.
            - Syntax:
                ```
                BufferedWriter <writerVariable> = new BufferedWriter(new FileWriter(<filename>));
                // or 
                BufferedWriter <writerVariable> = new BufferedWriter(new FileWriter(<fileVariable>));
                ```
            - Example:
                ```
                try (BufferedWriter myWriter = new BufferedWriter(new FileWriter("file"))) {...}
                ```
        - Note:
            - The _FileWriter_ can also take in a boolean as a second argument to toggle append mode.
    - Writing data                 
        - Writing text line by line is done though the _.write()_ method, using the _.newLine()_ to add a line break or new line.
        - Example:
            ```
            try (BufferedWriter myWriter = new BufferedWriter(new FileWriter("file"))) {
                myWriter.write("idkman");                                                // writes to the first line
                myWriter.newLine();                                                      // inserts a new line
                myWriter.write("idkman");                                                // writes to the second line 
            } catch (IOException e) {
                System.out.println("idkman"); 
            }
            ```