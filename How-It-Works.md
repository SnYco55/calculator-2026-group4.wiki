## Architecture

The application has three interfaces:

1. **CLI** - Command-line interface (Java)
2. **REST API** - Backend service (Spring Boot)
3. **Web UI** - Frontend interface (React)

All three use the same calculation engine. The engine parses and evaluates math expressions.

## Request Flow

```
User Input → Parser (ANTLR) → Expression Tree → Evaluator (Visitor) → Result
```

## Parser

Uses ANTLR4 to convert text into an expression tree.

Grammar file: `src/main/antlr4/Expr.g4`

**Supported operations:**
- Addition: `+`
- Subtraction: `-`
- Multiplication: `*`
- Division: `/`
- Power: `^`
- Functions: `sin`, `cos`, `tan`, `log`, `sqrt`
- Complex numbers: `3+4i`
- Constants: `π` (pi)

## Evaluator

The Evaluator traverses the expression tree and calculates results.

Uses the **Visitor Pattern** to separate evaluation logic from expression structure.

## Number Types

The system supports four number types:

| Type | Class | Description |
|------|-------|-------------|
| Real | MyReal | Decimal numbers (BigDecimal) |
| Rational | MyRational | Exact fractions |
| Complex | MyComplex | Real + imaginary parts |
| Generic | MyNumber | Interface for interoperability |

Operations with mixed types convert automatically.

## Angle Mode

Trigonometric functions support two modes:

- **RAD** - Radians (default)
- **DEG** - Degrees

Set in the request or in the UI settings.

## Services

`CalculatorService` handles:
- Parsing expressions with context (angle mode, precision)
- Converting results between fraction and decimal
- Input validation

## Visitor Pattern

Different traversal operations:

- **Evaluator** - Calculate the result
- **Printer** - Format as string
- **DepthCounter** - Count nesting levels
- **OpsCounter** - Count operations
- **NbsCounter** - Count numbers

## Frontend Architecture

**Components:**
- `Calculator.jsx` - Main component
- `Display.jsx` - Shows expression and result
- `Keypad.jsx` - Button interface
- `SettingsBar.jsx` - Angle mode and precision
- `Help.jsx` - Help documentation

Frontend calls API through `services/api.jsx`

State managed with React hooks (`useState`, `useEffect`)


