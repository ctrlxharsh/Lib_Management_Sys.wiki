# `main.cpp`  
This file contains the main workflow for the Library Management System. It first prompts the user to select either **Librarian** or **Student** mode.  
- If **Librarian**, the user must enter a unique ID and password.  
- If **Student**, the user must enter a unique ID.  
- Based on the selection, the system presents a list of operations specific to librarians or students. The program runs in an infinite loop until the user chooses to exit.  

## `person.h`  
This header file defines the **Person** class, which serves as a parent class for **Librarian** and **Student**.  

## `csvReadAndWrite.h`  
This file contains functions for reading and writing CSV files.  
- Functions like `csvRead` and `csvWrite` handle file operations.  
- If the required files do not exist, they are automatically created.  

## `librarian.h`  
This file defines the **Librarian** class, which inherits from **Person** and interacts with CSV files.  
- The librarian has a unique ID and password stored as **private** attributes to ensure security.  
- Provides **login** and **signup** functionality.  
- Librarians can perform various operations, such as:  
  - Viewing the student list and book list  
  - Checking assigned books  
  - Adding and removing books  
  - Removing students  

## `library.h`  
This file defines the **Library** class, which acts as a child class for both **Librarian** and **Student**.  
- It includes general library operations such as **borrowing** and **returning books**.  

## `student.h`  
This file defines the **Student** class, which inherits from **Person**.  
- Each student has a **unique ID** and **name**.  
- A student can log in using their ID and perform actions like **borrowing** or **returning books**.  
- Any applicable fines are calculated by the **Library** class.  

## `function.h`  
This file contains utility functions required in **`main.cpp`**.  
