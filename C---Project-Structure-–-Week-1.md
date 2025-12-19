# C++ Project Structure – Week 1

In the first week of development, the foundational structure of the C++ project was established to support future implementation work.

## Project Layout
A clear directory organization was introduced to separate different parts of the codebase:

- *src/* for application source code  
- *include/* for header files and interface definitions  
- *tests/* to reserve space for upcoming test implementations  

This layout was chosen to ensure maintainability and scalability.

## Initial Files
- An initial application entry file was created under the src/ directory.
- A header file was added to the include/ directory to prepare for future module definitions.
- A placeholder source file was placed in the tests/ directory to represent the testing layer.

## Build Configuration
- The project build process is managed using *CMake*.
- A root-level CMakeLists.txt file defines the basic build rules and compiler settings.
- The configuration was prepared to allow successful compilation from the early stages of development.

## Version Control Support
- A .gitignore file was included to prevent generated files and local artifacts from being tracked in the repository.

## Week 1 Summary
The work completed in this phase focused exclusively on structural preparation.
No functional logic or database integration has been introduced yet, as these tasks are scheduled for later development weeks.

Responsible: Taha Can Özdemir