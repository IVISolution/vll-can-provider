# VLL Features

> Korean: [ko/features.md](ko/features.md)

Use this document to look up the structure and syntax of VLL rules when writing them in a VSS overlay file. Why VLL is needed and how it is designed is in [concept.md](concept.md).

This document covers, in order:

- The structure of a rule (chapter 2), input and output signals (chapter 3), and directions (chapter 4)
- Writing logic: statements, values and expressions (chapter 5), choosing a result by condition (chapter 6), time and value changes (chapter 7)
- When no result value is produced (chapter 8), and examples (chapter 9)
- Operators and precedence (appendix A), and operators available per type (appendix B)

## 1. Features

The features VLL provides are as follows. R1 to R4 in the requirement column are the requirements in chapter 2 of [concept.md](concept.md).

| # | Feature | Syntax | Requirement | Section |
|---|---|---|---|---|
| F1 | Multiple input signals | One signal per line in `inputs`, several signals together | R1 | 2 |
| F2 | CAN signal input | `<Message>.<Signal>: nickname` in `inputs` | R1 | 3.1 |
| F3 | VSS signal input | `<VSS path>: nickname` in `inputs` | R2 | 3.1 |
| F4 | CAN output | `outputs` and `logic` of `actuate` | R4 | 4 |
| F5 | Assignment | `=`, `+=`, `-=`, `*=`, `/=`, etc. (accumulate with `this += x`) | — | 5.1 |
| F6 | Arrays | `[1, 2]`, `arr[0]` | — | 5.2 |
| F7 | Operators | Arithmetic, bitwise, comparison, logical, ternary | R1 | 5.3, appendix A |
| F8 | Decision table (`match`) | `match (a, b) { (1, _) => ..., (_, _) => ... }` | R3 | 6.1 |
| F9 | Conditional branches | `when (condition) => ...`, `else => ...` inside `match` | R3 | 6.2 |
| F10 | Change detection | `"ON" @is_updated`, `"ON" @changed_from("OFF")` | — | 7.1 |
| F11 | Update interval | `interval(nickname)` | — | 7.2 |
| F12 | Time conditions | `@after`, `@before`, `@at`, `@repeat` | — | 7.3 |

## 2. Structure of a rule

A rule is written in a VSS overlay file (`.vspec`) under the target VSS signal with the `vll` key. The standard VSS files are not changed.

```yaml
Vehicle.Speed:
  vll:
    derive:                         # calculate this VSS value from other signals
      inputs:                       # inputs: <signal address>: <nickname>
        - WHL_SPD11.WHL_SPD_FL: fl
        - WHL_SPD11.WHL_SPD_FR: fr
        - WHL_SPD11.WHL_SPD_RL: rl
        - WHL_SPD11.WHL_SPD_RR: rr
      logic: |                      # logic: VLL expressions
        this = (fl + fr + rl + rr) / 4
```

The keys of a rule are as follows.

| Key | Meaning |
|---|---|
| `vll` | Start of the VLL rule. A vss-tools extended attribute, merged with standard VSS at build time by `vspec export ... -e vll` |
| `derive` | Calculates the value of this VSS signal from input signals (chapter 4) |
| `actuate` | Calculates CAN signal values from the target value an app requested for this VSS signal, and sends them (chapter 4) |
| `inputs`, `outputs` | The list of input signals and the list of output CAN signals. One `<signal address>: <nickname>` per line; several lines for several signals |
| `logic` | VLL expressions that compute the value (chapters 5 to 7) |

An overlay can redefine the `datatype` of a VSS signal. For example, if fractional values are needed, the standard VSS `uint32` can become `double`.

## 3. Input and output signals

### 3.1 Signal addresses

The signal addresses written in `inputs` and `outputs` have the following forms.

| Address | Form | Where |
|---|---|---|
| CAN signal | `<Message>.<Signal>`: the message name and the signal name in the DBC file, joined by a dot. Example: `WHL_SPD11.WHL_SPD_FL` | `inputs`, `outputs` |
| VSS signal | A VSS path such as `Vehicle.Speed` | `inputs` |

```text
BO_ 902 WHL_SPD11: 8 ABS                                                  ← message name: WHL_SPD11
 SG_ WHL_SPD_FL : 0|14@1+ (0.03125,0.0) [0.0|511.96875] "km/h" ...         ← signal name: WHL_SPD_FL
```

Rules for signal addresses:

- CAN signals use the names defined in the DBC as they are, so addresses are not defined separately. The build checks them against the DBC and reports an error for a name that is not in the DBC.
- `outputs` take only CAN signals.
- A VSS signal used as input must also have a `vll` rule. The input VSS signal is calculated first, then this rule.
- Do not create circular references where two VSS signals use each other as input.

### 3.2 Nicknames

A nickname is the name by which the logic refers to an input or output signal. Rules for nicknames, checked at build time:

- The form is `[a-zA-Z_][a-zA-Z0-9_]*`.
- The following reserved words cannot be nicknames: `this`, `match`, `when`, `else`, `true`, `false`, `_`, `interval`, the time units (`ms`, `s`, `sec`, `m`, `min`, `h`, `hr`, `hour`), and C++ keywords.
- The same nickname cannot be used twice within the rule of one VSS signal.

### 3.3 `this`

`this` is the VSS signal the rule belongs to. Its meaning depends on the direction.

- In `derive`, the value assigned to `this` becomes the new value of that VSS signal, and `this` in an expression is the previous value of the signal.
- In `actuate`, `this` is the target value an app requested for that VSS signal.

## 4. Directions: derive and actuate

| Group | Direction | Keys | Used for |
|---|---|---|---|
| `derive` | CAN and VSS signals → this VSS signal | `inputs`, `logic` | Sensors, and the current value of actuators |
| `actuate` | This VSS signal → CAN signals | `outputs`, `logic` | Actuators |

The following rule reads whether the air conditioning is on from a CAN signal (`derive`) and sends the target value requested by an app to a CAN signal (`actuate`).

```yaml
Vehicle.Cabin.HVAC.IsAirConditioningActive:   # actuator
  vll:
    derive:
      inputs:
        - FATC11.CF_Fatc_AcnRqSwi: sw
      logic: |
        this = sw
    actuate:
      outputs:
        - TMU11.CF_Tmu_AirconCtr: out1
      logic: |
        out1 = this
```

`actuate` works as follows.

- When an app requests a target value for this VSS signal, `logic` runs, and when the value assigned to an output nickname changes, it is sent to the CAN signal written with that nickname in `outputs`. When no result value is produced, nothing is sent (chapter 8).
- Apps request a target value (Actuate) through the single actuator path of standard VSS. No separate signal is written for the target value.
- To use the value of a VSS signal as input of another VSS signal, list it in the `derive` `inputs` of that signal, not in `actuate` (3.1).

## 5. Basic logic syntax: statements, values, expressions

### 5.1 Statements and comments

Logic is a sequence of assignments. The `;` between statements can be omitted, but using `;` is recommended when several statements are on one line. Text after `#` or `//` is a comment.

```text
this = a + b
this += 1      # add 1 to the previous value
```

Assignments use `=` and the compound assignment operators (`+=`, `-=`, etc.). When the right-hand side of a compound assignment contains an operator, enclose the whole right-hand side in parentheses. For example, `this *= a + b` is calculated as `(this * a) + b`, not `this * (a + b)`, so write `this *= (a + b)`. The full list of assignment operators is in appendix A.

### 5.2 Values and types

The values that can be written in logic are as follows.

| Value | Example |
|---|---|
| Integer | `10`, `0x1F` |
| Floating point | `0.5` (exponent notation such as `1e-5` is not supported) |
| Boolean | `true`, `false` |
| String | `"ON"` |
| Array | `[1, 2, 3]`, accessed as `arr[0]` |

Type rules:

- The types are uint64, int64, double, bool, string and arrays of them. Structs (VSS struct) are not supported.
- VSS integer types (uint8 to uint64, int8 to int64) are handled as uint64 or int64 by sign, and float as double.
- Numeric types (uint64, int64, double) and bool can be mixed in calculations, and the result is converted to the type of the assigned signal. For example, assigning a double value to an int64 signal drops the fraction. This conversion is not reported as an error, and the range of the signal type (for example 300 for uint8) is not checked either.
- Write unit conversions in the expression (for example `this * 3.6`).
- string cannot be mixed with other types. Mixing them causes a compile error in the C++ code generated at build time.
- For arrays, only assigning an array value and indexing a nickname (`arr[0]`) are supported. Operations between arrays are not supported.

### 5.3 Expressions

Expressions can use unary, arithmetic, shift, comparison, bitwise, logical and ternary operators in the same form as C/C++. The operators and their precedence are in appendix A, and the operators available per type are in appendix B.

Rules for expressions:

- When mixing shift with comparison, the bitwise operators (`&`, `|`, `^`) with each other, or `&&` with `||`, make the order explicit with parentheses. Without parentheses the order may differ from C/C++ (appendix A).
- Logical operators on numbers treat any non-zero value as true. In arithmetic, bool counts `true` as 1 and `false` as 0.
- Both results of the ternary operator must be numbers, or both must be strings.
- When the divisor of `/` or `%` is 0, no result value is produced (chapter 8).

## 6. Choosing a result by condition: match and when

### 6.1 Decision table (`match`)

`match` writes a decision table, which lists the result for each combination of input values, as it is. Each line is a row of the table: the input values in parentheses are compared with the pattern of each line, and the value to the right of `=>` on the matching line is the result. The form is the same as Rust's `match`.

```text
this = match (manual, prndl) {
    (0, 1) => 126,
    (1, _) => 14 - prndl,
    (_, _) => 0
}
```

Rules for `match`:

- `match` is used only as the whole right-hand side of an assignment. It cannot be combined with other operators.
- The n-th position of a pattern is compared with the n-th input in the `match` parentheses.
- A pattern position holds a value (number, string, boolean, another nickname) or the wildcard `_`. `_` matches any value.
- A `!` before a value matches "when it is not that value".
- Negative numbers (`-1`) cannot be written in patterns; compare them with `when` (6.2).
- A result position can hold an expression, a `{ }` block or a `when` block (6.2).
- If no line matches, no result value is produced (chapter 8). To handle every input, put a line with `_` in every position last.
- Write the patterns of lines with different results so that they do not overlap. With overlapping patterns, the result may not follow the declaration order. For example, with `(0, 1) => 1`, `(1, _) => 2`, `(1, 4) => 1` in this order, the input `(1, 4)` would give 2 in declaration order, but the actual result is 1.

### 6.2 Conditional branches (`when`, `else`)

A `when` block in the result position of `match` splits the result again by condition after the pattern has matched. Use it for conditions a pattern cannot express, such as comparing magnitudes. It corresponds to a Rust match guard (`if`).

```text
this = match (active) {
  (1) => {
    when (force < -0.00001) => true,
    else => false
  },
  (_) => false
}
```

`when` conditions are checked from the top, and if none matches, the value of `else` is the result. If there is no `else` and no `when` matches, no result value is produced (chapter 8). The temperature setting rule in section 4.4 of [concept.md](concept.md) relies on this so that a target value out of range is not sent.

## 7. Time and value changes

### 7.1 Change detection (`@is_updated`, `@changed_from`)

`@is_updated` and `@changed_from` are placed after a pattern value and make the pattern match only when the input has just become that value. Use them to change the result at the moment one particular input among several changes.

| Syntax | Matches when |
|---|---|
| `"ON" @is_updated` | The input has just changed to `"ON"` |
| `"ON" @changed_from("OFF")` | The input has just changed from `"OFF"` to `"ON"` |
| `"ON" @changed_from(_)` | The input has just changed from any other value to `"ON"`. Same as `@is_updated` |

```text
this = match (ign, state) {
  ("ON" @changed_from("OFF"), "TURNING_OFF") => "TURNING_ON",
  (_, _) => state
}
```

### 7.2 Update interval (`interval`)

`interval(nickname)` is the time (ms) between the current and the previous update of that input.

- The time is not measured periodically; it is calculated when the input value changes. The same value arriving again is not an update, so the time in between is reflected at once when the value changes.
- The first update has no previous update, so no result value is produced (chapter 8).

```yaml
Vehicle.TraveledDistanceSinceStart:
  datatype: double
  default: 0
  vll:
    derive:
      inputs:
        - Vehicle.Speed: speed
      logic: |
        this += speed * interval(speed) / 3600   # km/h × ms / 3600 = m
```

To accumulate with `this +=`, give a start value with `default`. Without a start value, `this` has no value and no result value is produced.

The result of this example is an approximation. It multiplies the time since the previous update by the newly arrived speed, not by the speed during that time, so the error is large when the same speed lasts a long time and then changes. For example, after driving at 100 km/h for an hour and then stopping, the distance of that hour is not added.

### 7.3 Time conditions (`@after`, `@before`, `@at`, `@repeat`)

Time conditions match a pattern depending on how long a value has been held, or repeat a result periodically.

| Syntax | Position | Meaning |
|---|---|---|
| `"ON" @after(200ms)` | After a pattern value | Matches when the value has been held for 200 ms or more |
| `"ON" @before(200ms)` | After a pattern value | Matches within 200 ms after changing to the value |
| `"ON" @at(200ms)` | After a pattern value | Matches at the moment 200 ms after changing to the value |
| `=> this + 1 @repeat(1s)` | After a result | Repeats the result every second |

A time is written as an integer and a time unit. The time units are `ms`, `s` or `sec`, `m` or `min`, and `h`, `hr` or `hour`; without a unit, ms is used. Time unit names are reserved words and cannot be used as nicknames.

## 8. When no result value is produced

Running the logic produces no result value in the following cases.

- No line of `match` matches (6.1)
- No `when` condition matches and there is no `else` (6.2)
- The divisor of `/` or `%` is 0 (5.3)
- `interval(nickname)` is calculated on the first update of that input (7.2)
- The previous value of `this` is used, as in `this +=`, without a `default` (7.2)

When no result value is produced, in `derive` the VSS signal is not updated and keeps its previous value; in `actuate` no CAN signal is sent.

## 9. Examples

### 9.1 Gear lever (R3, decision table)

Calculates `SelectedGear` from the combination of the gear lever position and whether manual mode is on.

```yaml
Vehicle.Powertrain.Transmission.SelectedGear:
  vll:
    derive:
      inputs:
        - ECMPRDNL2.ManualMode: manual
        - ECMPRDNL2.PRNDL2: prndl
      logic: |
        this = match (manual, prndl) {
          (0, 1) => 126,
          (0, 2) => -1,
          (0, 3) => 0,
          (0, 4) => 127,
          (1, _) => 14 - prndl,
          (_, _) => 0
        }
```

As this is an example, some automatic-mode values (such as L) are left out.

### 9.2 Emergency braking (R3, state and value comparison)

Splits first by the state of the function, then by the magnitude of the braking force.

```yaml
Vehicle.ADAS.EBA.IsEngaged:
  vll:
    derive:
      inputs:
        - PRE_COLLISION.PRECOLLISION_ACTIVE: active
        - PRE_COLLISION.FORCE: force
      logic: |
        this = match (active) {
          (1) => {
            when (force < -0.00001) => true,
            else => false
          },
          (_) => false
        }
```

## Appendix A. Operators and precedence

The following table lists the operators available in VLL expressions, from the highest precedence. Operators in the same cell have the same precedence.

| Rank | Kind | Operators |
|---|---|---|
| 1 | Unary | `-`, `!`, `++`, `--` |
| 2 | Multiplication, division, remainder | `*`, `/`, `%` |
| 3 | Addition, subtraction | `+`, `-` |
| 4 | Shift | `<<`, `>>` |
| 5 | Relational | `<`, `<=`, `>`, `>=` |
| 6 | Equality | `==`, `!=` |
| 7 | Bitwise AND | `&` |
| 8 | Bitwise XOR | `^` |
| 9 | Bitwise OR | `\|` |
| 10 | Logical AND | `&&` |
| 11 | Logical OR | `\|\|` |
| 12 | Ternary | `condition ? value : value` |
| 13 | Assignment | `=`, `+=`, `-=`, `*=`, `/=`, `%=`, `&=`, `\|=`, `^=`, `<<=`, `>>=` |

This precedence is the same as in C/C++. However, the following combinations may be calculated in a different order in the generated C++ code, so always make the order explicit with parentheses.

| Combination | Order without parentheses may become | Write |
|---|---|---|
| Shift with comparison | `a < b << 2` → `(a < b) << 2` | `a < (b << 2)` |
| Bitwise `&`, `^`, `\|` together | `a \| b & c` → `(a \| b) & c` | `a \| (b & c)` |
| `&&` with `\|\|` | `a \|\| b && c` → `(a \|\| b) && c` | `a \|\| (b && c)` |
| Right-hand side of a compound assignment | `this *= a + b` → `this = (this * a) + b` | `this *= (a + b)` |

## Appendix B. Operators available per type

The available operators differ by type (○ allowed, ✕ not allowed).

| Operator | uint64 | int64 | double | bool | string |
|---|---|---|---|---|---|
| Increment, decrement `++` `--` | ○ | ○ | ○ | ✕ | ✕ |
| Arithmetic `+` `-` `*` `/` | ○ | ○ | ○ | ○ | `+` only |
| Remainder `%` | ○ | ○ | ✕ | ✕ | ✕ |
| Bitwise `&` `\|` `^` `<<` `>>` | ○ | ○ | ✕ | ○ | ✕ |
| Comparison `<` `>` `<=` `>=` `==` `!=` | ○ | ○ | ○ | ○ | ○ (the result cannot be assigned to a string) |
| Logical `&&` `\|\|` | ○ | ○ | ○ | ○ | ✕ |
| Ternary `? :` | ○ | ○ | ○ | ○ | ○ |
| Assignment | all | all | `=` `+=` `-=` `*=` `/=` | `=` `&=` `\|=` `^=` | `=` `+=` |
