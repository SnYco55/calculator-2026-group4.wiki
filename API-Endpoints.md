## Base URL

```
Local:       http://localhost:8080
Production:  https://calculator-2026-group4.onrender.com
```

---

## Parse Expression

### `POST /calculator/parse`

Evaluates a mathematical expression.

#### Request

```json
{
  "input": "2 + 3 * 4",
  "angleMode": "RAD",
  "precision": 2
}
```

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `input` | string | ✓ | The math expression to evaluate |
| `angleMode` | string | ✗ | `RAD` or `DEG` (default: `RAD`) |
| `precision` | number | ✗ | Decimal places 0-10 (default: 2) |

#### Response

**Success:**
```json
{
  "result": "14"
}
```

**Error:**
```json
{
  "timestamp": "2024-01-01T12:00:00.000+00:00",
  "status": 400,
  "error": "Bad Request",
  "message": "Division by zero"
}
```

#### Examples

Simple calculation:
```bash
curl -X POST http://localhost:8080/calculator/parse \
  -H "Content-Type: application/json" \
  -d '{"input":"2+3*4"}'
```

With trigonometry:
```bash
curl -X POST http://localhost:8080/calculator/parse \
  -H "Content-Type: application/json" \
  -d '{"input":"sin(π/2)","angleMode":"RAD"}'
```

With complex numbers:
```bash
curl -X POST http://localhost:8080/calculator/parse \
  -H "Content-Type: application/json" \
  -d '{"input":"(3+4i)+(1+2i)"}'
```

---

## Convert Result

### `POST /calculator/convert-result`

Converts between decimal and fraction representations.

#### Request

```json
{
  "result": "0.5",
  "precision": 2
}
```

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `result` | string | ✓ | The number to convert |
| `precision` | number | ✗ | Decimal places (default: 2) |

#### Response

```json
{
  "result": "1/2"
}
```

#### Example

```bash
curl -X POST http://localhost:8080/calculator/convert-result \
  -H "Content-Type: application/json" \
  -d '{"result":"0.5","precision":2}'
```

---

## Health Check

### `GET /calculator/health`

Check if the API is running.

#### Response

```
OK
```

---

## Operations Reference

### Arithmetic Operators

| Operator | Symbol | Example |
|----------|--------|---------|
| Addition | `+` | `5 + 3` = `8` |
| Subtraction | `-` | `5 - 3` = `2` |
| Multiplication | `*` | `5 * 3` = `15` |
| Division | `/` | `6 / 3` = `2` |
| Power | `^` | `2 ^ 3` = `8` |

### Mathematical Functions

| Function | Notation | Example |
|----------|----------|---------|
| Sine | `sin(x)` | `sin(π/2)` = `1` |
| Cosine | `cos(x)` | `cos(0)` = `1` |
| Tangent | `tan(x)` | `tan(π/4)` = `1` |
| Logarithm | `log(x)` | `log(10)` = `1` |
| Square Root | `sqrt(x)` | `sqrt(16)` = `4` |

### Constants

| Name | Symbol | Value |
|------|--------|-------|
| Pi | `π` | `3.14159...` |

---

## Input Formats

### Real Numbers
```
3.14
-2.5
1E-10
```

### Rational Numbers
```
1/2
3/4
-5/3
```

### Complex Numbers
```
3+4i
1-2i
5i
```

---

## Status Codes

| Code | Meaning |
|------|---------|
| `200` | Success |
| `400` | Bad request or invalid expression |
| `500` | Server error |

