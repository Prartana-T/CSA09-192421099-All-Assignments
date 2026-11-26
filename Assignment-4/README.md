# CSA09-192421099-Assignment4
**Assignment 4 – CO4: Event-Driven GUI Design**  
Course: Programming in Java (CSA09)

## Student details
- Name: Prartana T
- Register Number: 192421099
- Java version: Update this with the output of `java -version`
- IDE: Visual Studio Code

## Project structure
```text
CSA09-192421099-Assignment4/
├── Task01/
├── Task02/
├── Task03/
├── Task04/
├── Task05/
├── Task06/
│   └── database/
└── README.md
```

## Requirements
- JDK 17 or later (JDK 27 is also suitable)
- Visual Studio Code
- Extension Pack for Java
- MySQL Server 8.0+ for Task 6
- MySQL Connector/J added to the Java classpath for Task 6

## Compile and run (Tasks 1–5)
Open the project folder in VS Code. Open a terminal in the task folder and run:

```powershell
javac -encoding UTF-8 *.java
java MainClassName
```

Use the main class name shown in each task's source file:
- Task01: `FeePaymentApp`
- Task02: `AppointmentDesk`
- Task03: `LibrarySearchApp`
- Task04: `DrawingPad`
- Task05: `CurrencyConverter`

## Task 6 setup
1. Run `Task06/database/schema.sql` in MySQL Workbench.
2. Add MySQL Connector/J to the classpath.
3. Update database URL, username, and password in `Task06/Database.java`.
4. Compile and run `EventRegistrationApp`.

Example PowerShell commands (replace the JAR path with your own):
```powershell
javac -cp ".;C:\path\to\mysql-connector-j.jar" *.java
java -cp ".;C:\path\to\mysql-connector-j.jar" EventRegistrationApp
```

## Task result notes
Update this section after running each program and recording genuine screenshots:
- Task 1: Fee payment form with validation and service separation.
- Task 2: Appointment booking form with department-based doctor refresh.
- Task 3: Resizable library search interface.
- Task 4: Drawing pad stores and redraws mouse-click points.
- Task 5: Currency converter supports button and Enter-key conversion.
- Task 6: Event registration with validation, duplicate prevention, filtering, export, and JDBC persistence.

## Evidence
Place genuine screenshots of your own program execution inside the matching Task folder. Suggested names:
- `Task01/output.png`
- `Task02/output.png`
- `Task03/small.png`, `medium.png`, `large.png`
- `Task04/before-minimize.png`, `after-restore.png`
- `Task05/valid.png`, `invalid.png`
- `Task06/normal.png`, `invalid.png`, `duplicate.png`, `filtered.png`

Do not use illustrative mockups as execution evidence.

## GitHub submission
Create the repository named `CSA09-192421099-Assignment4`, then push this folder. Commit progressively, with at least one commit for each task.
