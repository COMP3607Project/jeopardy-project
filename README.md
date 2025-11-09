# Jeopardy Project

A Java-based Jeopardy game application developed for COMP 3607 at the University of the West Indies.

## Table of Contents
- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Building the Project](#building-the-project)
- [Running the Application](#running-the-application)
- [Running Tests](#running-tests)
- [Technologies Used](#technologies-used)
- [Contributors](#contributors)

## Overview
This project is a Java implementation of a Jeopardy-style game, developed as part of the COMP 3607 coursework at the University of the West Indies.

## Prerequisites
- **Java Development Kit (JDK)**: Version 17 or higher
- **Maven**: Version 3.6 or higher
- **IDE** (optional): IntelliJ IDEA, Eclipse, or VS Code with Java extensions

## Project Structure
```
jeopardy-project/
├── README.md
└── project/
    ├── pom.xml
    ├── src/
    │   ├── main/
    │   │   ├── java/
    │   │   │   └── com/
    │   │   │       └── project/
    │   │   │           └── Main.java
    │   │   └── resources/
    │   └── test/
    │       └── java/
    └── target/
```

## Getting Started

### Clone the Repository
```bash
git clone https://github.com/COMP3607Project/jeopardy-project.git
cd jeopardy-project/project
```

### Verify Java Installation
```bash
java -version
```
Ensure you have JDK 17 or higher installed.

### Verify Maven Installation
```bash
mvn -version
```

## Building the Project

Navigate to the `project` directory and build using Maven:

```bash
cd project
mvn clean install
```

This will:
- Clean any previous builds
- Compile the source code
- Run tests
- Package the application

## Running the Application

### Using Maven
```bash
mvn exec:java -Dexec.mainClass="com.project.Main"
```

### Using Java directly
```bash
java -cp target/classes com.project.Main
```

## Running Tests

Execute all tests using Maven:

```bash
mvn test
```

For verbose test output:
```bash
mvn test -X
```

## Technologies Used
- **Java**: Version 17
- **Maven**: Build automation and dependency management
- **JUnit** (if applicable): Unit testing framework

## Contributors
COMP 3607 Students - University of the West Indies

---

**Course**: COMP 3607  
**Institution**: University of the West Indies  
**Academic Year**: 2025
