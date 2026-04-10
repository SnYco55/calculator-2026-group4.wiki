# Getting Started

## Build the Project

```bash
mvn clean install
```

Compiles Java code, runs tests, and creates a JAR file.

---

## Usage Guide

Choose one of the three ways to use the calculator:

### Option 1: Interactive CLI Calculator

Run the command-line interface with REPL (Read-Eval-Print Loop):

```bash
mvn compile exec:java -Dexec.mainClass="calculator.Main"
```

This starts an interactive calculator where you can:
- Enter arithmetic expressions
- Type `help` for detailed instructions
- Type `exit` to stop

### Option 2: Java API Server

Start the REST API server (runs on port 8080):

```bash
mvn spring-boot:run
```

Or package and run the JAR:

Linux / macOS:
```bash
mvn package
java -jar target/*.jar
```

Windows (PowerShell):
```bash
mvn package
java -jar target\calculator-cucumber-0.5.0.jar
```

The API will be available at `http://localhost:8080`

### Option 3: Web Interface (React Frontend)

#### Local Development Setup

Navigate to the frontend folder:

```bash
cd frontend
npm install
npm start
```

The web interface will run on `http://localhost:3000`

**Note:** The backend API must be running on port 8080

Start the backend in another terminal:

```bash
mvn spring-boot:run
```

#### Online Deployed Version

Before accessing the web interface, wake up the API backend first:

1. Visit: `https://calculator-2026-group4.onrender.com/calculator/health` (takes 1-2 minutes)
2. Once the API has started, access the web interface at: `https://calculator-2026-group4.vercel.app`

---

## Run All Tests

```bash
mvn package
```

This will:
- Compile Java source code
- Execute JUnit 5 unit tests
- Execute Cucumber BDD scenarios
- Run JaCoCo coverage analysis
- Package the backend API into a JAR file

## View Test Coverage

After running `mvn package`, test coverage reports are generated in:

```
target/site/jacoco/
```

## View JavaDoc

After running `mvn package`, JavaDoc documentation is generated in:

```
target/reports/apidocs/
```


