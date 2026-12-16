# Studio 5000 Motion Control Project

## Overview

This project controls a single-axis winch using a CompactLogix 5069-L306ERM
controller and a Kinetix 5300 servo drive in Studio 5000 Logix Designer.

The operator uses three buttons to jog up, jog down, and establish or
return to Home. The PLC tracks cable depth, supervises travel, monitors
motor torque and records the first cause of a fault.

Axis test mode is disabled. The project is configured for a physical drive.

## What changed since the original project

| Original design | Current bench program |
|---|---|
| Controller Loop Back simulation | Axis test mode disabled for the physical drive |
| Four buttons, including a target move | Three buttons. The separate target-position command was removed. |
| PLC point 04 for the upper switch | The PLC reads the home switch through the drive. |
| Slow PLC jog search followed by Immediate homing | The drive performs the switch search and reversal using MAH. |
| Proposed 0.02-inch incremental backoff | The native home sequence finishes 2 inches below the switch. |
| Simulated ±90° soft limits | PLC travel checks in inches with a stopping allowance. Native axis soft limits are disabled. |
| Search timeout intended to latch a fault | Ordinary search expiry requests a stop and records a status. A failed stop can still latch a fault. |

The `CaptureFirstFault` routine records the first cause of a fault. The
program distinguishes 24 fault sources and tracks peak torque separately
for upward and downward jogging.

## Development status

The bench project contains 13 ladder routines, 153 rungs and 248 tags.
Offline logic checks passed. Studio 5000 verification and physical
testing remain outstanding.

Save a backup before making changes. Open the file as a separate offline project
and run **Verify Controller**. Confirm switch polarity, direction of travel,
brake operation, stopping distances and fault recovery on the machine
before loaded testing.

**Protection settings** — The first scan disables the optional torque,
stall and jog-hold trips. Torque monitoring remains active. The PLC travel
checks depend on the configured geometry and reference. They do not
provide an independent physical travel safeguard.

## Project configuration

| Setting | Current value |
|---|---|
| Controller | 5069-L306ERM, revision 36.11 |
| Drive | Kinetix 5300, 2198-C1020-ERS, `K5300_Drive` |
| Motor | MPL-A430P-M |
| Input module | 5069-IB16/A |
| Task / program / routine | `MainTask` / `MainProgram` / `MainRoutine` |
| Motion group | `Primary_Motion_Group`, 2 ms update |
| Axis | `Servo_Axis`, 360° per motor revolution |
| Gear ratio / drum diameter | 70:1 / 6 inches |
| Maximum depth / maximum search | 72 inches each |
| Home backoff | 2 inches |
| Search timeout | 60 seconds |

## Input assignments

| Input | Program tag | Function |
|---|---|---|
| `Local:1:I.Pt00.Data` | `Jog_Button` | Hold to jog up |
| `Local:1:I.Pt01.Data` | `Jog_Down_Button` | Hold to jog down |
| `Local:1:I.Pt02.Data` | `Home_Trigger` | Home, return, acknowledge a fault or clear the reference |
| `Servo_Axis.HomeInputStatus` | `Home_Limit_Switch` | Upper switch. A value of 1 means active. |

The original point 03 target command and point 04 switch assignment are
no longer used for those functions. `Fault_Reset_Trigger` is a separate
software request with no dedicated button in the three-button layout.

## Normal operation

### Startup and axis enable

**Allow about 1 minute and 30 seconds from power-on for motion to arm.**
This is the observed bench startup time, including controller and drive
boot time. Leave all three buttons released. No button press is needed
to arm the drive during a normal startup.

The PLC waits for healthy
connections, valid input data and a stationary axis. It requires 500 ms of
stable idle feedback followed by 250 ms with the controls released.
These intervals exclude controller and drive boot time.

When the checks pass and no blocking fault exists, `Motion_Armed` sets
automatically. Arming alone does not command movement. A valid request
enables the servo using MSO. After motion demand ends, a 250 ms idle
timer allows the PLC to issue MSF.

The brake monitor counts servo starts over 60 seconds. It warns at 12
starts and blocks a new enable at 15 until a slot expires. A cooldown is
a temporary restriction.

### Jogging and speed restrictions

Hold one jog button to move. Release it to request a controlled stop.
Pressing both buttons inhibits jogging. Release both and allow the axis
to stop before requesting a direction again.

| Condition | Up | Down |
|---|---|---|
| No valid Home, switch clear | 1 in/s | 1 in/s |
| Valid Home, switch clear | 650 motor RPM | 650 motor RPM |
| Upper switch active | Blocked | 1 in/s away from switch |

Travel checks can further restrict either direction. If the upper switch
activates during an upward jog, the PLC requests a stop. Pressing a jog
button during automatic homing or return requests cancellation. Release
the controls and wait for standstill before jogging again.

## Homing sequence

### Button behavior

**A short Home press can start motion.** Its function depends on the
current fault and reference status.

| Button duration and condition | Action |
|---|---|
| Short press, up to 3 seconds, eligible fault present | Request a verified fault reset on release. |
| Short press, no fault and no valid Home | Start a switch search on release if the switch is clear and the axis is ready. |
| Short press, no fault and valid Home | Return to the 2-inch backoff position if outside the 0.05-inch tolerance and the move is permitted. |
| More than 3 but less than 7 seconds at rest | No new command. |
| At least 7 seconds at an eligible standstill | Clear `Home_Valid`. The next qualifying short press starts a new search. |

### Search and backoff

1. The PLC checks the switch, drive readiness, search profile and backoff clearance.
2. MAH searches upward at 3,900°/s, equivalent to 650 motor RPM. This is faster than an unreferenced manual jog.
3. At the switch, the drive reverses and returns at 1,336.9°/s, approximately 1 in/s.
4. The PLC checks for measured reversal, switch release, native home completion and the expected final position.
5. After the endpoint settles for 100 ms and the checks pass, the PLC sets `Home_Valid`. The switch reference is zero depth. The resting position is 2 inches below it.

The initial backoff is part of MAH. A later short Home press with a valid
reference uses an absolute MAM move to return to that same position.

If the switch is already active, a new search is blocked. If the search
runs out of time or available travel, the PLC requests a stop without
establishing Home. Check `Diagnostic_Travel_Code` before retrying.

## Position and travel limits

Positive axis motion winds upward. Cable depth increases downward.
With a valid reference, `Cable_Depth_In` and `Depth_Feet` report depth
from the switch reference. The 72-inch depth setting includes the
2-inch backoff.

The PLC requests a stop before the nominal boundary, using a calculated
deceleration distance plus a 0.5-inch margin. The search has its own
72-inch budget with a stopping allowance.

**Before homing, the jog origin resets whenever both jog buttons are
released.** Repeated jogs can therefore exceed 72 inches of total travel.
Do not rely on the unreferenced depth reading as an absolute position.

### Inch-to-degree conversion

```text
Drum circumference = π × 6 in ≈ 18.8496 in
Motor degrees per inch = (360 × 70) / 18.8496 ≈ 1,336.90°/in
Home backoff position = −2 × 1,336.90 ≈ −2,673.80°
Cable depth in inches = (PLC_Home_Origin_Deg − ActualPosition) / Motor_Deg_Per_Inch
```

The calculation assumes a constant effective drum diameter. Check actual
cable travel against the indicated depth as the cable winds.

## Faults and diagnostics

### Drive shuts off during motion

If the drive loses power while the winch is moving, the sequence fault
remains latched after power returns. **The operator must press and release
Home to clear the fault** before normal operation can resume.

1. Release all buttons and allow the controller and drive to finish starting.
2. Confirm the fault is present, the cause has been resolved, the winch is stationary, the load is secure and the servo is off.
3. Press and release Home within 3 seconds. The PLC checks the axis reset result and drive status before clearing the fault.
4. If the fault remains or returns, stop and report it for investigation.

**Do not press Home again to check whether the reset worked.** Once the
fault clears, a short Home press can start motion.

### Diagnostic tags

| MainProgram tag | What to check |
|---|---|
| `Readiness_Code` | 0 ready, 1 drive link, 2 input link or quality, 3 settling or inhibited, 4 release controls, 5 brake cooldown, 6 axis fault, 7 PLC trip, 8 invalid parameters, 9 motion requested or active |
| `Motion_Armed` | Whether the PLC has armed motion. Direction limits still apply. |
| `Sequence_Fault` and `First_Fault_Source` | Active latch and saved first cause. The source remains visible after reset. |
| `Diagnostic_Travel_Code` | Limit, restriction or Home search outcome |
| `Home_Ref_Detail` | Additional information for fault source 213 |
| `Diagnostic_Axis_Fault` | Current axis fault word |

The companion fault guide lists individual fault codes and reset conditions.

## Motor performance

The `Motor_Performance` trend is configured for 10 ms sampling. Its five
pen definitions cover torque estimate, current feedback, actual RPM,
commanded RPM and speed error. Confirm the displayed ranges after import.

| MainProgram tags | Recorded value |
|---|---|
| `Peak_Jog_Up_Torque_Pct`, `Peak_Jog_Down_Torque_Pct` | Highest sampled torque magnitude in each jog direction, including acceleration |
| `Peak_Run_Up_Torque_Pct`, `Peak_Run_Down_Torque_Pct` | Highest steady-running magnitude after 250 ms without acceleration or deceleration and within 10 RPM of commanded speed |

Peaks are percentages of rated motor torque and persist across button
presses. Run entry or a rising edge on `Diagnostic_Reset` clears all four
peaks. A diagnostic reset does not clear machine faults or brake counts.
