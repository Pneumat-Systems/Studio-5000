# Studio 5000 Motion Control Project

## Overview

This project controls a single-axis simulated winch using a CompactLogix
5069-L306ERM and a Kinetix 5300 drive configuration in Studio 5000 Logix
Designer.

The project is being developed and initially validated without the physical
machine. The axis uses Controller Loop Back test mode for simulated motion.
PLC input points are used for the jog buttons, home button, target-move button,
and a PLC-based home-limit switch input.

The intended application provides:

- Jog up and down while the corresponding button is held
- A button-operated homing sequence with a search timeout
- A PLC input used as the home-limit switch
- A configurable move away from the home switch after homing
- Slow motion when the axis is not homed or the home limit is active
- Position tracking, target moves, soft travel limits, and velocity tracking
- Inch-to-degree conversion based on configurable gear ratio and drum diameter

## Development status

The following behavior was previously reported as working:

- Jog up and down
- Inch-to-degree conversion
- Position tracking in both directions
- Velocity tracking
- Soft travel limits and fault reset

The following behavior is being rebuilt or still needs to be confirmed in the
current project:

- Short-press/long-press home-button behavior
- PLC-input home search with a 60-second timeout
- Slow-speed selection while unhomed or while the home limit is active
- Upward-jog stop when the home limit activates
- Backoff move after homing
- Completion and timeout handling for the entire homing sequence
- Rung comments for the final implementation

Update this section after each feature is added and verified.

## Project configuration

| Setting | Current design |
|---|---|
| Controller | 5069-L306ERM |
| Main task | `MainTask` |
| Main program | `MainProgram` |
| Main routine | `MainRoutine` |
| Motion group | `Primary_Motion_Group` |
| Motion axis | `Servo_Axis` |
| Associated drive | `K5300_Drive` |
| Axis test mode | Enabled, Controller Loop Back |
| Axis units | Degrees |
| Axis scaling | 360 degrees per motor revolution |
| Motion group update period | 2 ms, as previously shown |
| Simulated soft travel limits | Approximately +90° and -90° |

Confirm these values in the current `.ACD` project before treating them as
authoritative. The project should be saved as a separate backup before major
changes.

## Input assignments

The following point assignments were visible in the project:

| Input | Use |
|---|---|
| `Local:1:I.Pt00.Data` | Jog up button |
| `Local:1:I.Pt01.Data` | Jog down button |
| `Local:1:I.Pt02.Data` | Home button |
| `Local:1:I.Pt03.Data` | Target-position move button |
| `Local:1:I.Pt04.Data` | Home-limit switch input |

`Local:1:I.Pt04.Data` was shown driving the `Home_Limit_Switch` tag. Verify that
the address is still correct in the recovered project.

The fault-reset button is represented by `Fault_Reset_Trigger`. Verify which
physical input drives it before connecting hardware.

### Input polarity convention

The ladder should use `Home_Limit_Switch = 1` to mean that the home limit is
active. If the real switch is wired normally closed, invert its input in the
input-mapping rung so that the rest of the program still sees `1` when the
switch is tripped.

## Normal operation

### Axis enable

`Machine_Enable` enables the axis through the MSO instruction. Motion requests
should not be accepted unless the axis is enabled and ready.

### Jogging

- `Jog_Up_Request` commands the upward MAJ.
- `Jog_Down_Request` commands the downward MAJ.
- The two jog requests are interlocked so that opposite directions are not
  requested together.
- Releasing a jog button removes its request and allows the jog-stop logic to
  issue MAS.
- A home search or pending home stop blocks manual jog requests.
- The ordinary `Jog_Stop_Request` rung must remain able to stop a jog; do not
  inhibit it with home-search interlocks.

### Target position move

The target move uses MAM. It should be permitted only when:

- The machine is enabled
- `Home_Valid` is true
- No home search or home stop is active
- The home-limit switch is inactive
- The requested position is within the configured soft travel limits

## Homing sequence

### Button behavior

The home button is timed with `Home_Press_Timer`.

| Button hold duration | Intended action |
|---|---|
| Greater than 0 and up to 3 seconds | Start a home search after release |
| More than 3 and less than 7 seconds | No action |
| 7 seconds or longer | Clear `Home_Valid` |

The RTO accumulates the button hold time. An OSF detects release, a MOV copies
the accumulated duration into `Home_Press_Duration_ms`, and comparison
instructions decide whether the press was short enough to start homing. An OSR
on the timer's done bit generates the long-press reset pulse.

### Search behavior

1. A qualifying short press latches `Home_Search_Active`.
2. The old `Home_Valid` state is cleared while searching.
3. A TON runs for 60,000 ms.
4. A slow upward MAJ searches for the PLC home-limit input.
5. When `Home_Limit_Switch` becomes active, `Home_Switch_Found` is latched.
6. If the timer expires first, `Home_Timeout_Fault` is latched.
7. Either switch detection or timeout sets `Home_Stop_Request`.
8. The search state is cleared and the homing MAS stops the search jog.
9. If the switch was found and the MAS completes, MAH runs with the configured
   Immediate home sequence.

The PLC input switch is used by the ladder search logic. The MAH instruction is
configured for Immediate homing; it does not itself perform the PLC input
search.

### Backoff behavior

After MAH completes, the intended sequence is:

1. Latch `Home_Backoff_Active`.
2. Execute a separate MAM instruction with Move Type `1` (Incremental).
3. Move downward by `Home_Backoff_Distance_In`, converted to axis degrees.
4. Use the slow limit-active speed.
5. Wait for the MAM to complete and for `Home_Limit_Switch` to become inactive.
6. Only then set `Home_Valid` and clear the homing sequence flags.

The backoff instruction should use its own `MOTION_INSTRUCTION` tag, such as
`Home_Backoff_MAM_Control_Tag`.

#### Current simulation distance and soft-limit mismatch

The current simulation backoff setting is intended to be 0.02 inches:

- 0.02 in × 1,336.90 degrees/in ≈ 26.74°
- This fits inside the current -90° soft limit, assuming downward motion is
  negative.

A two-inch backoff would be approximately 2,674° and would exceed the current
±90° simulated limits. Do not change the backoff to two inches until the
negative travel limit has been configured to allow that travel plus margin.

Confirm the sign of the backoff position from the axis trend: if downward
manual jog makes `ActualPosition` decrease, the backoff position should be
negative. If downward jog increases position, use a positive backoff value.

## Speed restrictions

The intended jog-speed selection is:

| `Home_Valid` | `Home_Limit_Switch` | Manual jog behavior |
|---:|---:|---|
| 0 | 0 | Up/down allowed at no-home slow speed |
| 1 | 0 | Up/down allowed at normal speed |
| 0 or 1 | 1 | Up blocked; down allowed at limit slow speed |

The manual jog MAJs use `Selected_Jog_Speed_DegPerSec`. The speed-selection
logic chooses the limit speed first when the limit is active, otherwise the
no-home speed when not homed, otherwise the normal jog speed.

The home-search MAJ uses the no-home slow speed. The target MAM is blocked
while unhomed, while homing is active, while a homing stop is pending, or while
the home-limit input is active.

### Simulation starting speeds

These are software-test values, not final machine settings:

| Tag | Type | Example value |
|---|---|---:|
| `Jog_Speed_InPerSec` | REAL | 0.005 |
| `NoHome_Jog_Speed_InPerSec` | REAL | 0.001 |
| `Limit_Jog_Speed_InPerSec` | REAL | 0.001 |

All degree-per-second speed tags should also be `REAL`.

If the home limit activates during an upward manual jog, the upward request must
drop and the jog-stop logic must issue MAS. The jog-stop request rung includes
an alternate branch using `Home_Limit_Switch` and the upward MAJ control tag's
`.IP` bit to request that stop.

## Inch/degree conversion

The current design uses these parameters:

- Gear ratio: 70:1
- Motor scaling: 360 degrees per motor revolution
- Drum diameter: 6 inches
- Drum circumference: π × 6 inches ≈ 18.8496 inches

Calculation:

```text
Motor_Degrees_Per_Drum_Revolution = 360.0 * Gear_Ratio
Degrees_Per_Inch =
    Motor_Degrees_Per_Drum_Revolution /
    (3.14159265 * Drum_Diameter_In)

Target_Position_Deg =
    Target_Position_In * Degrees_Per_Inch

Jog_Speed_DegPerSec =
    Jog_Speed_InPerSec * Degrees_Per_Inch

Actual_Velocity_InPerSec =
    Servo_Axis.ActualVelocity / Degrees_Per_Inch

Command_Velocity_InPerSec =
    Servo_Axis.CommandVelocity / Degrees_Per_Inch
