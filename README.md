# University Administration System

A Qt/C++ desktop application for managing students, professors and courses at a university.

## Overview

The application is a comprehensive University Administration System with a range of powerful features designed to streamline administrative tasks and enhance the efficiency of university operations.

## Key Features

1. **User Access Control**
    - The admin has full control over adding students or professors to courses.
    - Ability to edit and update course, student, and professor information.

2. **Intuitive User Interface**
    - The program boasts a user-friendly interface with sorted tables and comboBoxes, simplifying data retrieval and search operations.

3. **Data Management**
    - The admin can remove students or professors from specific courses or delete them from the entire program.
    - Auto-complete search functionality by name, code, or title for quick data retrieval.

4. **Data Export and Import**
    - Easily export and import basic information to/from CSV files.

5. **Secure Authentication**
    - Robust security measures with hash functions to protect user authentication.

6. **Lecture Schedule Management**
    - Efficiently organize lecture schedules to prevent conflicts and ensure smooth class operations.

7. **Student Filtering**
    - Filter and organize students by course or grade, making it easier to manage and track student progress.

8. **Shortcuts**
    - Utilize convenient shortcuts for quick data saving and opening.

## Tech Stack

- C++17
- Qt (Core, GUI, Widgets), built with qmake (`DeadData.pro`)
- Qt Designer `.ui` forms and a Qt resource file (`resources.qrc`)
- SHA-256 password hashing via `QCryptographicHash`
- Plain-text and CSV files for storage (no database)

## Repository Structure

```
Source Code/   Qt project: DeadData.pro, C++ sources, .ui forms, image assets
Umls/          Class, object, sequence and use case diagrams (PNG and PDF)
```

## Installation

1. Install Qt (a version providing Qt Widgets, with qmake) and a C++17 compiler.
2. Clone the repository:
   ```bash
   git clone https://github.com/Ziyad-HF/DashBoard-System.git
   cd "DashBoard-System/Source Code"
   ```
3. Build:
   ```bash
   qmake DeadData.pro
   make
   ```
   Alternatively, open `DeadData.pro` in Qt Creator and build from there.

## Usage

Run the built `DeadData` executable. The application opens on a sign-in window, with a separate sign-up window for new administrators.

The code reads and writes administrator credential files (`<username>.txt` and `code.txt`) at the relative path `../final-project-deaddata/DeadData/admins & codes/` (see `authwindow.cpp` and `signupwindow.cpp`). Create that folder relative to the build directory, and a `code.txt` file inside it, before signing up.

Students, professors and courses can be exported to and imported from CSV files from the main window (menu actions use Qt file dialogs filtered to `*.csv`).

## Documentation

UML diagrams are in the `Umls/` folder: class diagram, object diagram, sequence diagram and use case diagram.

## Team / Credits

This project is a collaborative effort by a dedicated team of developers and was created under the guidance of experienced supervisors.

- Zyiad Hossam
- Mahmoud Mohamed
- Amgad Atef
- Habiba Salama
- Luna Eyad
- Aya Eyad

### Supervision By
- Dr. Ahmed Hesham
- Eng. Mohamed Mostafa

## License

No license file is included in this repository.

## Contact

Ziyad ElFayoumy - [LinkedIn](https://www.linkedin.com/in/ziyad-el-fayoumy)
