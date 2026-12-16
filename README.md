# University Library Management System

A simple Java console application for managing students, books, book availability, and borrowing records.

## Requirements
- Java Development Kit (JDK) 11 or later
- A terminal or Java IDE such as IntelliJ IDEA, Eclipse, or VS Code

## Project structure

```text
University_Library_Management_System/
├── src/
│   ├── Book.java
│   ├── Student.java
│   ├── LibraryService.java
│   └── Main.java
├── Requirements_and_Modeling.md
├── UML_Class_Diagram.puml
└── README.md
```

## Compile and run

From the project root:

```bash
javac -d out src/*.java
java -cp out Main
```

## Implemented functions
1. Add a student with a unique university ID.
2. Add a book with a unique ISBN and copy count.
3. Display books with at least one available copy.
4. Borrow a book if the student exists and a copy is available.
5. Display the books borrowed by a student.

## Notes
- The program starts with one sample student and two sample books so the borrowing and display functions can be demonstrated immediately.
- Data is stored in memory and will reset when the program is restarted. Persistent database storage is not part of the supplied minimum requirements.
- This project implements Parts 3 and 4. Testing evidence and code-quality analysis belong to Part 5.
