# Module 5 — Dart Object-Oriented Programming Assignment

<p align="center"><strong>A small Dart assignment demonstrating class organization and object-oriented concepts.</strong></p>

## Table of Contents
- [Overview](#overview)
- [Learning Objectives](#learning-objectives)
- [Repository Structure](#repository-structure)
- [Class Responsibilities](#class-responsibilities)
- [Technology](#technology)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Run the Program](#run-the-program)
- [Concepts to Review](#concepts-to-review)
- [Extension Ideas](#extension-ideas)
- [Project Scope](#project-scope)
- [License](#license)

## Overview
This repository contains a Dart programming assignment focused on organizing a small program into multiple files and representing person-related roles with classes.

The visible source files include a person class, student and teacher classes, role-related definitions, and a `main.dart` entry point. The assignment is suitable for practicing Dart syntax and foundational object-oriented programming.

## Learning Objectives
- Create and use classes in Dart.
- Separate related code into individual source files.
- Represent related entities with reusable models.
- Understand how student and teacher concepts relate to a person abstraction.
- Practice constructors, fields, methods, and object creation.
- Improve code readability through file and responsibility separation.

## Repository Structure
```text
Module-5-Assignment-/
├── main.dart
├── person.dart
├── student.dart
├── teacher.dart
├── role.dart
└── README.md
```

## Class Responsibilities
The following descriptions are based on the source file names; consult the code for exact fields and method behavior.

| File | Intended responsibility |
|---|---|
| `person.dart` | Common person-related properties or behavior |
| `student.dart` | Student-specific representation |
| `teacher.dart` | Teacher-specific representation |
| `role.dart` | Role-related definitions |
| `main.dart` | Creates objects and runs the sample program |

This separation helps keep the entry point focused on demonstrating the classes rather than defining every type in one file.

## Technology
- Dart programming language
- Dart SDK
- Any editor with Dart support, such as VS Code or Android Studio

Flutter is not required to run a standalone Dart console program.

## Prerequisites
Install the Dart SDK, or install Flutter (which includes Dart). Verify the installation:

```bash
dart --version
```

## Getting Started

Clone the repository:
```bash
git clone https://github.com/nurul-00/Module-5-Assignment-.git
cd Module-5-Assignment-
```

No third-party package installation is required unless additional dependencies are introduced later.

## Run the Program
Run the entry point:
```bash
dart run main.dart
```

You can also run:
```bash
dart main.dart
```

If the runtime reports an import error, check that all referenced Dart files are in the expected relative locations.

## Concepts to Review
When studying the assignment, try to explain:
1. What data belongs in the base person representation?
2. Which properties or methods are specific to students?
3. Which properties or methods are specific to teachers?
4. How are role definitions represented?
5. How does `main.dart` create and use the objects?
6. Would inheritance, composition, or interfaces make the relationships clearer?

These questions can help prepare for a code walkthrough or viva.

## Extension Ideas
- Add validation for required person fields.
- Add constructors with named parameters.
- Add methods that demonstrate behavior specific to each role.
- Add a small collection of person objects and iterate over them.
- Add unit tests for model behavior.
- Improve documentation comments for public classes and methods.

## Project Scope
This is an educational Dart assignment rather than a complete school or student-management application. Do not infer authentication, database storage, network APIs, or a graphical interface from the presence of person-related classes.

## License
No explicit open-source license is currently specified. Unless a license is added, the source remains subject to the repository owner's rights. Contact the owner before reuse or redistribution.
