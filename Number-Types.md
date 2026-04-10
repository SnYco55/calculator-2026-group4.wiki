The calculator supports four types of numbers. They automatically convert when needed.

---

## MyReal

Decimal numbers with arbitrary precision.

**Implementation:** Java `BigDecimal`

**Special states:** NaN, positive infinity, negative infinity

**Format examples:**
```
3.14
-2.5
0.0001
1E-10
```

**Supported operations:**
- Arithmetic: `+`, `-`, `*`, `/`, `^`
- Trigonometric: `sin()`, `cos()`, `tan()` (respects angle mode)
- Logarithmic: `log()`, `sqrt()`
- Other: absolute value

---

## MyRational

Exact fractions (numerator / denominator).

**Automatically simplified:** `2/4` becomes `1/2`

**Avoids rounding errors**

**Format examples:**
```
1/2
3/4
22/7
-5/3
```

**Supported operations:**
- Arithmetic: `+`, `-`, `*`, `/`
- Converts to `MyReal` when needed

---

## MyComplex

Complex numbers with real and imaginary parts.

**Format:** `a + bi` where `a` is real and `b` is imaginary

**Format examples:**
```
3+4i
1-2i
5i
-3+0i
```

**Supported operations:**
- Arithmetic: `+`, `-`, `*`, `/`
- Power: `(3+4i)^2`
- Functions: `sqrt()`, `log()`

---

## MyNumber

Generic interface for type interoperability.

Used internally to allow different number types to work together.

---

## Type Conversions

When operations mix different types, automatic conversion happens:

```
MyReal + MyRational       →  MyReal
MyReal + MyComplex        →  MyComplex
MyRational + MyComplex    →  MyComplex
```

**Examples:**
```
2 + (1/2)     = 2.5             (MyReal)
2 + 3i        = 2+3i            (MyComplex)
(1/3) + 2i    = 0.333...+2i     (MyComplex)
```

---

## Output Formats

**Real numbers** (with precision, default 2 decimal places):
```
3.14
0.50
```

**Rational numbers** (as simplified fractions):
```
1/2
3/4
22/7
```

**Complex numbers:**
```
3+4i
1-2i
-5+3i
```

---

## Precision

The `precision` parameter controls decimal places (0-10).

**Default:** 2

**Affects:**
- How fractions convert to decimals
- How real numbers are displayed

**Example:**

Request with precision 4:
```json
{
  "input": "1/3",
  "precision": 4
}
```

Response:
```json
{
  "result": "0.3333"
}
```

