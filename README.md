Campus Course & Records Manager



Project Overview

Campus Course & Records Manager (CCRM) is a console-based Java SE application designed for 
institutes to manage students, courses, enrollments, grades, transcripts, and file 
operations like import/export and backup.
It demonstrates core Java concepts including OOP (encapsulation, inheritance, 
polymorphism, abstraction), file I/O with NIO.2, Streams API, Date/Time API, enums, 
lambdas, design patterns (Singleton & Builder), exception handling, and a menu-driven CLI.



How to Run

Requirements

JDK 20 or later (tested on JDK 24)

Console/terminal for running the application

Compilation & Execution

Open terminal and navigate to the project root folder where the src directory exists.

Compile all Java files (example for Linux/macOS): javac -d bin -sourcepath src $(find src -name "*.java")

Run the main class:
java -cp bin edu.ccrm.cli.MainApp (For Windows CMD, adapt commands accordingly)




Features

Student Management: Add, update, deactivate students; enroll/unenroll in courses; print profiles and transcripts.

Course Management: Add, update, deactivate courses; assign instructors; search/filter courses by instructor, department, semester using Streams.

Enrollment & Grading: Enroll/unenroll students with business rules (max credits), record marks, calculate letter grades, generate transcripts.

File Operations: Import/export CSV files for students and courses; backup data to timestamped folders; recursive utilities for backup analysis.

CLI Menu: Interactive, menu-driven console for all operations with robust input validation.





Evolution of Java (Brief Timeline)

1995: Java 1.0 released – platform-independent bytecode.

1998: Java 2 introduced Swing and Collections.

2004: Java 5 introduced Generics, Enhanced for loop, Autoboxing.

2014: Java 8 introduced Lambda expressions, Streams API, Date/Time API.

2017: Java 9 introduced Modules.

2021: Java 17 (LTS) with enhanced pattern matching and sealed classes.




Java ME vs Java SE vs Java EE
Feature			Java ME (Micro Edition)			Java SE (Standard Edition)			Java EE (Enterprise Edition)
Purpose			Embedded/mobile devices			Desktop and general-purpose apps	Large-scale enterprise apps
API Support		Lightweight, limited APIs		Full Java APIs						Java SE + APIs for web, EJB, Servlets
Platform		Resource-constrained devices	PCs, servers						Application servers
Use Cases		Mobile apps, embedded systems	Desktop apps, tools, CLI apps		Web apps, distributed apps




Java Architecture: JDK, JRE, JVM



JVM (Java Virtual Machine): Executes compiled bytecode, platform-independent.

JRE (Java Runtime Environment): JVM + standard libraries needed to run Java apps.

JDK (Java Development Kit): JRE + tools to develop, compile, and debug Java apps.




Installing & Configuring Java on Windows

Download JDK from Oracle
.

Run installer and follow prompts.

Set JAVA_HOME environment variable to JDK installation directory.

Add %JAVA_HOME%\bin to the system PATH.

Verify installation by running:

java --version
javac --version




How to Run the Project Using VS Code


Open VS Code

Open the project folder

Click on File > Open Folder...

Select the root folder of your project (the one containing src/ and other folders).

Open a Terminal in VS Code

Go to Terminal > New Terminal from the top menu.

This will open a terminal in the project root folder.

Compile the Project

Use the Java compiler (assuming JDK is installed and added to your PATH):

javac -d bin -sourcepath src src/edu/ccrm/cli/MainApp.java


This compiles your code and outputs class files into a bin folder.

Run the Application

Run the main class using:

java -cp bin edu.ccrm.cli.MainApp





Mapping:


Topic								Files/Classes
Encapsulation						domain.Person, domain.Student, domain.Course
Inheritance & Polymorphism			domain.Person (abstract), domain.Student, domain.Instructor
Interfaces & Abstract Classes		service.*Service interfaces and implementations
Lambdas & Streams					Course search/filter in CourseService using Streams
Enums								domain.Semester, domain.Grade
Exception Handling					Custom exceptions in exceptions.*
Design Patterns						Singleton: config.AppConfig
									Builder: domain.Course.Builder
File I/O (NIO.2)					io.ImportExportService, io.BackupService
CLI & Control Flow					cli.MainApp and menu classes
Date/Time API						Enrollment dates, backup timestamps
Recursion Utility					util.RecursiveUtils for backup directory size






Enabling Assertions

To enable assertions, run the program with the -ea flag:

java -ea -cp bin edu.ccrm.cli.MainApp

Assertions check program invariants (like non-null IDs, valid credit limits).

Sample Data & Usage

Sample CSV files for students and courses are in the /data folder.
Import these via the CLI menu options to test import/export features.

Thank you!

Feel free to explore and contribute.