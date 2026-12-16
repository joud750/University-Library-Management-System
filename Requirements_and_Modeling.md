# University Library Management System
## Part 3: Requirements and Software Modeling

### 1. System Overview
The University Library Management System manages student library members, book records, book availability, and borrowing records. The implementation is based on the five functional requirements supplied in the project brief.

### 2. Functional Requirements

| ID | Requirement | Description |
|---|---|---|
| FR-01 | Register Library Member (Student) | The system shall allow adding a student using a unique University ID, full name, and department email. |
| FR-02 | Add Book to Catalog | The system shall allow adding a book using a unique ISBN, title, author, and total available copies. |
| FR-03 | Display Available Books | The system shall display catalog books whose available copy count is greater than zero, including ISBN and availability count. |
| FR-04 | Borrow a Book | The system shall allow a registered student to borrow an available book. The available copy count is decreased by one and the borrowing record is saved. |
| FR-05 | Display Student's Borrowed Books | The system shall display all books currently borrowed by a specific student using the student's University ID. |

### 3. Main Domain Classes

**Student**
- Attributes: `studentId`, `name`, `departmentEmail`, `borrowedBooks`
- Responsibilities: store student information and the books currently borrowed by the student.

**Book**
- Attributes: `isbn`, `title`, `author`, `availableCopies`
- Responsibilities: store book information, report availability, and update the available copy count.

**LibraryService**
- Attributes: `students`, `catalog`
- Responsibilities: register students, add books, display available books, process borrowing, and retrieve a student's borrowed books.

### 4. Relationships
- `LibraryService` manages multiple `Student` objects.
- `LibraryService` manages multiple `Book` objects in the catalog.
- A `Student` can borrow zero or more books.
- A book can be borrowed by multiple students, subject to the available copy count.

### 5. Assumptions and Validation
- University ID and ISBN must be unique.
- A student must be registered before borrowing a book.
- A book must exist in the catalog and have at least one available copy before it can be borrowed.
- The system does not include returning books, fines, reservations, or login because these are not listed in the supplied minimum functional requirements.
- The project brief contains two wordings of FR-01: one says University ID and full name, while the detailed specification also mentions department email. This model includes department email to satisfy the more detailed wording.

### 6. UML Class Diagram
The PlantUML source is provided in `UML_Class_Diagram.puml`. It can be rendered using PlantUML or imported into a compatible UML tool.
