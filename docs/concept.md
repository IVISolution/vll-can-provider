# VLL Concept

> Korean: [ko/concept.md](ko/concept.md)

VLL (VSS Logic Language) is a small domain-specific language for defining, in a VSS overlay file, the mapping rules between the CAN signals of each vehicle model and standard VSS signals. Mapping rules written in VLL (VLL rules) are turned into C++ code at build time and included in the VLL CAN Provider. The VLL CAN Provider calculates VSS values from the CAN signals it receives and passes them to the KUKSA Databroker, and converts the actuator target values requested by apps into CAN signals and sends them. For another vehicle model, the provider source code is not changed; the VLL CAN Provider is rebuilt with the DBC file and the overlay file of that model.

This document covers, in order:

- The problems of implementing mapping rules directly in provider code (chapter 1), and the requirements derived from them (chapter 2)
- The three design decisions made to meet the requirements: mapping rules are defined in a VSS overlay file (chapter 3), written in a small domain-specific language (chapter 4), and turned into C++ code at build time (chapter 5)
- How the VLL CAN Provider works at run time (chapter 6) and how each requirement is met (chapter 7)

How to write rules and the syntax are in [features.md](features.md).

## 1. Background: the standard does not say how a VSS value is made

### 1.1 VSS defines only the meaning of a signal

With VSS, apps read vehicle data by standard names such as `Vehicle.Speed`, regardless of the vehicle model. But VSS does not say which value goes into that name; that is the job of a provider. A provider is a program that reads vehicle signals and passes VSS values to the KUKSA Databroker.

| What VSS defines (WHAT) | What it leaves open (HOW) |
|---|---|
| Name, data type, unit, meaning | From which CAN signals, with which calculation, the value is made |

The mapping depends on the vehicle model and the project, so each provider usually implements its own. As a result, the rules that make the same VSS signal are implemented again in many providers.

### 1.2 In real vehicles, signals do not map one-to-one

In a real vehicle, one VSS signal may need several CAN signals combined, another VSS signal as input, or a different calculation depending on a condition. The following cases come from openDBC, a public dataset.

| Case | VSS signal | How it is calculated |
|---|---|---|
| Hyundai: speed | `Vehicle.Speed` | Average of the four wheel speed signals |
| Toyota: moving | `Vehicle.IsMoving` | Takes `Vehicle.Speed`, itself the average of four wheel speeds, as input; a speed of 0 means standing still |
| GM: gear lever | `Vehicle.Powertrain.Transmission.SelectedGear` | The result depends on the combination of two CAN signals. The same value 4 means D in automatic mode and 10th gear in manual mode |
| Toyota: emergency braking | `Vehicle.ADAS.EBA.IsEngaged` | True when the function is on (state match) and the braking force is negative (magnitude comparison) |

The references are at openDBC commit [`48c7f06c`](https://github.com/commaai/opendbc/tree/48c7f06c6f27c41e7169242acb03ef9775658deb). openDBC calculates speed in an internal variable (`vEgoRaw`); in VLL this value corresponds to `Vehicle.Speed`.

- Hyundai speed: [`car/hyundai/carstate.py` L89](https://github.com/commaai/opendbc/blob/48c7f06c6f27c41e7169242acb03ef9775658deb/opendbc/car/hyundai/carstate.py#L89) — averages the four wheel speeds of `WHL_SPD11` with [`parse_wheel_speeds()`](https://github.com/commaai/opendbc/blob/48c7f06c6f27c41e7169242acb03ef9775658deb/opendbc/car/interfaces.py#L287)
- Toyota moving: [`car/toyota/carstate.py` L82–L90](https://github.com/commaai/opendbc/blob/48c7f06c6f27c41e7169242acb03ef9775658deb/opendbc/car/toyota/carstate.py#L82-L90) — first calculates the average of the four wheel speeds (`vEgoRaw`), then uses it for `standstill = abs(vEgoRaw) < 1e-3`
- GM gear lever: [`dbc/generator/gm/gm_global_a_powertrain.dbc` L310](https://github.com/commaai/opendbc/blob/48c7f06c6f27c41e7169242acb03ef9775658deb/opendbc/dbc/generator/gm/gm_global_a_powertrain.dbc#L310) — signal comment `When ManualMode is Active, Value is 13=L1 ... 4=L10`
- Toyota emergency braking: [`car/toyota/carstate.py` L80](https://github.com/commaai/opendbc/blob/48c7f06c6f27c41e7169242acb03ef9775658deb/opendbc/car/toyota/carstate.py#L80) — `stockAeb = PRECOLLISION_ACTIVE and FORCE < -1e-5`

The other direction is the same. To convert the driver's target temperature `Vehicle.Cabin.HVAC.Station.Row1.Driver.Temperature` (°C) into `TMU11.CF_Tmu_TempSet` (steps 0 to 20) of the Hyundai DBC, each temperature range needs a different formula, and a value outside the range must not be sent.

| Target temperature T (°C) | `CF_Tmu_TempSet` |
|---|---|
| 16 ≤ T ≤ 17 | 0 |
| 17 < T < 27 | (T − 17) × 2 |
| 27 ≤ T ≤ 30 | 20 |
| Otherwise | Not sent |

This temperature mapping is an example for explanation, not the signal specification of a real vehicle.

### 1.3 Problems with implementing mapping rules directly in provider code

Mapping rules like those in 1.2 are usually implemented directly in the provider source code, in a general-purpose programming language such as C++ or Python. openDBC also implements them in Python, in a `carstate.py` per vehicle make. This has the following problems.

- The mapping rules are part of the provider source code. A new vehicle model means changing and re-verifying the source code, and the rules alone are hard to share or reuse.
- Signal specifications often give the result for each input combination as a table. Once the table is turned into conditional statements, the person responsible for the specification can hardly check the implementation against the original table.
- Errors such as a wrong signal name or a type mismatch may only show up at run time.

Model-specific mapping rules cannot go into the standard VSS files either, because standard VSS is a shared definition used by many apps and providers.

## 2. Requirements

The background in chapter 1 leads to the following requirements. R1 to R4 are mappings that rules must be able to express; R5 to R7 are about how rules are managed and checked.

### 2.1 Mappings to express

| # | Requirement | Background | Example |
|---|---|---|---|
| R1 | Calculate with several CAN signals together | One VSS value comes from several CAN signals (1.2 Hyundai speed) | Four wheel speeds → speed |
| R2 | Use other VSS signals as input | An already calculated value is used again as input (1.2 Toyota moving) | Speed → moving |
| R3 | Choose the result by combinations of input values and by comparisons | The same CAN value changes meaning with another signal (1.2 GM gear lever), and a state and the magnitude of a value are checked together (1.2 Toyota emergency braking) | Gear lever, emergency braking |
| R4 | Calculate actuator target values and send them to CAN | The other direction also needs a different formula per range, and a value out of range must not be sent (1.2 temperature setting) | Target temperature → temperature setting step |

### 2.2 Managing and checking mapping rules

| # | Requirement | Background |
|---|---|---|
| R5 | Mapping rules are defined apart from the provider source code, and standard VSS and the DBC are not changed | With rules in the source code, the source code changes for every vehicle model. Standard VSS is a shared definition used by many apps and providers (1.3) |
| R6 | Whoever reviews the signal specification can review the mapping rules directly | Code made of conditional statements is hard to check against the original table (1.3) |
| R7 | Syntax errors, signal definition errors and type errors in rules are found before deployment | Errors may only show up at run time (1.3) |

## 3. Mapping rules are defined in a VSS overlay file (R5)

A VSS overlay file adds nodes, or attributes to existing nodes, without changing the standard VSS files; it is supported by vss-tools, the standard VSS tooling. VLL rules are written in an overlay file (`.vspec`) under the target VSS signal with the `vll` key, and vss-tools merges them with standard VSS at build time. The mapping rules are thus kept apart from the provider source code, and the standard VSS files and the DBC file are not changed.

The VLL CAN Provider is built from three inputs.

| Input | Defines | In this project |
|---|---|---|
| DBC file | CAN messages and signals of a vehicle model | Used as is |
| Standard VSS | Name, type and unit of the signals apps read | Used as is |
| VSS overlay file | Additions to standard VSS | VLL rules are written here |

For another vehicle model, the DBC file and the overlay file of that model are used.

## 4. Mapping rules are written in a small domain-specific language (R1–R4, R6)

### 4.1 Why a domain-specific language instead of a general-purpose one

Two ways of writing mapping rules were compared. A domain-specific language (DSL) is a language designed for one purpose, like SQL or regular expressions.

| Approach | Notes |
|---|---|
| A general-purpose language such as C++ or Python | The language covers much more, and implementation details come along, so the mapping rules alone are hard to read and review |
| **A small domain-specific language (DSL)** | Provides mainly what requirements R1 to R4 need, so a rule holds only its input signals and its calculation |

The Toyota emergency braking rule of 1.2, written the openDBC way and in VLL:

openDBC implements it in Python code per vehicle make ([`car/toyota/carstate.py` L80](https://github.com/commaai/opendbc/blob/48c7f06c6f27c41e7169242acb03ef9775658deb/opendbc/car/toyota/carstate.py#L80)).

```python
ret.stockAeb = bool(cp_acc.vl["PRE_COLLISION"]["PRECOLLISION_ACTIVE"] and cp_acc.vl["PRE_COLLISION"]["FORCE"] < -1e-5)
```

In VLL it is attached to a VSS signal in a VSS overlay file.

```yaml
Vehicle.ADAS.EBA.IsEngaged:
  vll:
    derive:
      inputs:
        - PRE_COLLISION.PRECOLLISION_ACTIVE: active
        - PRE_COLLISION.FORCE: force
      logic: |
        this = active && force < -0.00001
```

In openDBC the mapping is implemented in Python code per vehicle make, and the result goes into a field (`stockAeb`) of `CarState`, an internal openDBC structure. In VLL the mapping rule is attached to a standard VSS signal (`Vehicle.ADAS.EBA.IsEngaged`), and the rule holds only its input signals and its calculation. The same rule written split by state and by the magnitude of the value is in section 9.2 of [features.md](features.md).

### 4.2 What a VLL rule consists of (R1, R2)

A VLL rule belongs to one VSS signal and consists of a list of input signals (`inputs`) and logic (`logic`) that calculates the value of that VSS signal. Each line of the input list holds an input signal and the name (nickname) by which the logic refers to it. `this` in the logic is the VSS signal the rule belongs to. `derive` means calculating the value of this VSS signal from input signals; the opposite direction, `actuate`, is described in 4.4.

CAN signals defined in the DBC are referenced as inputs in the form `<Message>.<Signal>`. The following rule calculates `Vehicle.Speed` as the average of four wheel speed CAN signals (R1).

```yaml
Vehicle.Speed:
  vll:
    derive:
      inputs:
        - WHL_SPD11.WHL_SPD_FL: fl
        - WHL_SPD11.WHL_SPD_FR: fr
        - WHL_SPD11.WHL_SPD_RL: rl
        - WHL_SPD11.WHL_SPD_RR: rr
      logic: |
        this = (fl + fr + rl + rr) / 4
```

Other VSS signals can also be referenced as inputs. The following rule uses the `Vehicle.Speed` calculated above as input to calculate `Vehicle.IsMoving` (R2). In this case the input VSS signal is calculated first, then this rule.

```yaml
Vehicle.IsMoving:
  vll:
    derive:
      inputs:
        - Vehicle.Speed: speed
      logic: |
        this = speed > 0
```

### 4.3 Decision tables become `match` (R3, R6)

Signal specifications often come with a decision table that lists the result for each combination of input values. When such a table is turned into if/else statements, a missing row or a changed condition order easily makes the implementation differ from the specification. VLL writes each row of the table as one line of `match`, so whoever reviews the specification can check it against the implementation line by line.

The GM gear lever case of 1.2, as a decision table and in VLL side by side:

| manual | prndl | SelectedGear | VLL |
|---|---|---|---|
| 0 | 1 | 126 (P) | `(0, 1) => 126,` |
| 0 | 2 | -1 (R) | `(0, 2) => -1,` |
| 0 | 3 | 0 (N) | `(0, 3) => 0,` |
| 0 | 4 | 127 (D) | `(0, 4) => 127,` |
| 1 | any | 14 − prndl | `(1, _) => 14 - prndl,` |
| otherwise | | 0 | `(_, _) => 0` |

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

The values follow the VSS `SelectedGear` definition (0 = Neutral, positive = forward gears, negative = reverse, 126 = Park, 127 = Drive). As this is an example, some automatic-mode values (such as L) are left out.

The `match` syntax follows Rust's `match`. Rust's `match` compares a value with several patterns and chooses the result by the matching pattern. VLL does not invent a new syntax; it uses this form, familiar to developers, as it is.

```rust
// Rust
let gear = match (manual, prndl) {
    (0, 1) => 126,
    (1, _) => 14 - prndl,
    _      => 0,
};
```

Conditions that a pattern cannot express, such as comparing magnitudes, are written with `when` inside `match`. The temperature setting rule in 4.4 is an example of `when`.

### 4.4 The other direction: sending actuator target values to CAN (R4)

All rules up to 4.3 are `derive`: they calculate the value of a VSS signal from input signals. The opposite direction is written with `actuate`.

| Group | Direction | Used for |
|---|---|---|
| `derive` | CAN and VSS signals → this VSS signal | Sensors, and the current value of actuators |
| `actuate` | This VSS signal → CAN signals | Actuators |

Apps request a target value (Actuate) through the single actuator path of standard VSS, and the VLL CAN Provider receives that target value and runs the `actuate` logic. VLL does not define a separate signal for the target value. To use the value of a VSS signal as input of another VSS signal, list it in the `derive` `inputs` of that signal, not in `actuate` (4.2).

The temperature setting case of 1.2 in VLL:

```yaml
Vehicle.Cabin.HVAC.Station.Row1.Driver.Temperature:
  vll:
    derive:
      inputs:
        - DATC12.CR_Datc_DrTempDispC: temp
      logic: |
        this = temp
    actuate:
      outputs:
        - TMU11.CF_Tmu_TempSet: out1
      logic: |
        out1 = match (this) {
          (_) => {
            when (this >= 16.0 && this <= 17.0) => 0,
            when (this > 17.0 && this < 27.0) => (this - 17.0) * 2,
            when (this >= 27.0 && this <= 30.0) => 20
          }
        }
```

The `actuate` logic runs when an app requests a target value for this VSS signal, and the value assigned to the output nickname (`out1`) is sent to the CAN signal. `(_)` is a pattern that matches any value. When no `when` condition matches, no result value is produced, so a target value outside 16 to 30 °C is not sent to CAN.

## 5. Mapping rules are turned into C++ code at build time (R7)

VLL rules are not interpreted at run time. They are turned into C++ code at build time, compiled and included in the VLL CAN Provider, so errors in rules are found before deployment.

![VLL CAN Provider build](diagrams/vll-concept-build.svg)

- The errors found at build time are syntax errors, signal addresses that are not in the DBC or VSS, and type errors such as calculating with strings and numbers mixed.
- The same step also produces a VSS file (JSON) that merges standard VSS and the overlay. It contains the types changed and the signals added in the overlay, so the KUKSA Databroker must run with this file instead of the standard VSS file.
- The target device gets the VLL CAN Provider and the merged VSS file. The DBC file and the overlay sources are not needed at run time.

The build-time checks are limited to the errors above. Whether an actuator output is safe for the vehicle is not checked; VLL checks do not replace the functional safety verification of the vehicle.

## 6. How the VLL CAN Provider works at run time

In the following figure, each line inside the VLL CAN Provider is one VLL rule.

![VLL CAN Provider runtime](diagrams/vll-concept-runtime.svg)

The VLL CAN Provider works at run time as follows.

- The VLL CAN Provider runs outside the KUKSA Databroker and connects to it through the kuksa.val.v2 API (gRPC). The Databroker is not replaced or changed.
- Received CAN frames are decoded into physical values with the scale and offset defined in the DBC, then passed to VLL rules as inputs. VLL rules do not apply scale and offset again.
- When an input signal changes, the rules that use it are calculated again, and the calculated VSS values are passed to the Databroker. A rule that takes another VSS signal as input is calculated after that input signal (for example wheel speeds → `Vehicle.Speed` → `Vehicle.IsMoving`).
- When an actuator target value is received from the Databroker, the `actuate` logic runs, and when the result changes, it is converted into CAN signals and sent. There is no periodic sending.
- Apps use only standard VSS signals. For another vehicle model the apps are not changed; only the DBC file and the overlay file change.

## 7. How each requirement is met

The requirements of chapter 2 are met as follows.

| # | Requirement | How it is met | Section |
|---|---|---|---|
| R1 | Calculate with several CAN signals together | List several CAN signals in `inputs` and calculate with them together in the logic | 4.2 |
| R2 | Use other VSS signals as input | List VSS signals in `inputs`. The input VSS signal is calculated first | 4.2, 6 |
| R3 | Choose the result by combinations of input values and by comparisons | Combinations of input values are `match` patterns; magnitude comparisons are `when` conditions | 4.3 |
| R4 | Calculate actuator target values and send them to CAN | Write the output CAN signals and the logic in `actuate`. Nothing is sent when no result value is produced | 4.4 |
| R5 | Define mapping rules apart from the provider source code, without changing standard VSS and the DBC | Write VLL rules in a VSS overlay file and merge it with standard VSS at build time | 3 |
| R6 | Whoever reviews the signal specification can review the mapping rules directly | A rule holds only its input signals and calculation, and one row of a decision table is one line of `match` | 4.1, 4.3 |
| R7 | Find errors in rules before deployment | Turn VLL rules into C++ code at build time and compile it | 5 |
