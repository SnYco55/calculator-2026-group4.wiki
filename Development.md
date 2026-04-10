## Project Structure

### Backend

```
src/main/java/
  api/
    ├── CalculatorApiApplication.java
    └── CalculatorController.java
  
  calculator/
    ├── Calculator.java
    ├── Expression.java
    ├── Operation.java
    ├── Value.java
    ├── Plus.java
    ├── Minus.java
    ├── Times.java
    ├── Divides.java
    ├── Pow.java
    ├── MyReal.java
    ├── MyRational.java
    ├── MyComplex.java
    ├── AngleMode.java
    ├── Main.java
    └── ...
  
  services/
    └── CalculatorService.java
  
  visitor/
    ├── Visitor.java
    ├── Evaluator.java
    ├── Printer.java
    ├── DepthCounter.java
    ├── OpsCounter.java
    └── NbsCounter.java
  
  parser/
    └── ExpressionParser.java

src/main/antlr4/
  └── Expr.g4
```

### Frontend

```
frontend/src/
  components/
    ├── Calculator.jsx
    ├── Display.jsx
    ├── Keypad.jsx
    ├── SettingsBar.jsx
    └── Help.jsx
  
  services/
    └── api.jsx
  
  App.js
  App.css
  index.js
  index.css
```

---

## Prerequisites

- Java 25 or later
- Maven 3.8+
- Node.js 18+ and npm
- Git

---

## Adding a New Operation

To add a new math operation (e.g., modulo `%`):

### Step 1: Create the operation class

`src/main/java/calculator/Modulo.java`

```java
public class Modulo extends Operation {
    public Modulo(Expression left, Expression right) {
        super(left, right);
    }
    
    @Override
    protected Value op(Value a, Value b) {
        // Implement modulo logic
        return a.modulo(b);
    }
}
```

### Step 2: Update ANTLR grammar

`src/main/antlr4/Expr.g4`

Add to the `expr` rule:
```antlr
| expr '%' expr    # Modulo
```

### Step 3: Rebuild

```bash
mvn clean install
```

### Step 4: Test

```bash
curl -X POST http://localhost:8080/calculator/parse \
  -H "Content-Type: application/json" \
  -d '{"input":"10 % 3"}'
```

---

## Adding a New Function

To add a new function (e.g., `abs()`):

### Step 1: Update grammar

`src/main/antlr4/Expr.g4`

Add function name to the list:
```antlr
| func=('sin'|'cos'|'tan'|'log'|'sqrt'|'abs') '(' expr ')'
```

### Step 2: Implement logic

Add to the parser or evaluator implementation.

### Step 3: Test

```bash
curl -X POST http://localhost:8080/calculator/parse \
  -H "Content-Type: application/json" \
  -d '{"input":"abs(-5)"}'
```

---

## Writing Tests

### Unit Test

`src/test/java/calculator/MyFeatureTest.java`

```java
@Test
void testNewFeature() {
    Calculator calc = new Calculator();
    Expression expr = new Parser().parse("2 + 2");
    Value result = calc.eval(expr);
    assertEquals("4", result.toString());
}
```

### Run Tests

```bash
mvn test
```

### Run Specific Test

```bash
mvn test -Dtest=MyFeatureTest
```

---

## Building

### Full Build

```bash
mvn clean install
```

Compiles code, runs tests, generates reports.

### Build Frontend

```bash
cd frontend
npm run build
```

Output in `frontend/build/`

---

## Debugging

### Java Debugging

```bash
mvn -Dmaven.surefire.debug test
```

Connect debugger to port 5005.

### Frontend Debugging

Use browser DevTools: `F12`

Recommended: React DevTools browser extension

---

## Common Issues

### Port 8080 in use

Change port in `application.properties`:
```properties
server.port=8081
```

### ANTLR code not generated

```bash
mvn clean
mvn generate-sources
```

### Maven build fails

```bash
mvn clean
mvn install
```

### npm issues

```bash
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

---

## Code Style

- Follow existing code conventions
- Run tests before committing
- Write clear commit messages
- Keep code documented


