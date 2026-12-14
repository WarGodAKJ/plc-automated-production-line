# How the three controllers coordinate

[Project overview](../README.md) · [Performance](performance.md) · [Project files](../controls/)

Each station runs its own CODESYS ladder program. The controllers exchange status over OPC UA and drive a shared ProtoTwin model. The integration used a 10 ms PLC scan. Network updates and simulated motion can span multiple scans, so handoffs rely on acknowledgments.

```mermaid
flowchart LR
    P["Punch · SoftPLC06"] -->|Puck available| A["Arm · SoftPLC09"]
    A -->|Pickup complete| P
    A -->|Part offered| S["Sorter · SoftPLC03"]
    S -->|Ready and part taken| A
    S -. Entry beam broken .-> L["Load next puck"]
    L -.-> P
```

The dotted path represents the loading rule. It describes when to release a new part into the model. The solid paths carry station status.

## Signal ownership

A single controller writes each shared status in its global variable list. The receiving controller reads a local copy. The table uses the logical names from the final design. [Earlier exports](../controls/README.md) differ in spelling and scope.

| Writer | Signal | How the receiver uses it |
| --- | --- | --- |
| Punch | `Punch_DnReady` | Indicates the infeed can accept a part. |
| Punch | `Punch_PartAvailable` | Allows the arm to start pickup at the return position. |
| Arm | `Arm_PartTaken` | Confirms that the arm has lifted clear of the punch. |
| Sorter | `Sort_DnReady` | Permits placement when the downstream path is clear. |
| Arm | `Arm_PartAvailable` | Announces the placed part to the sorter. |
| Sorter | `Sort_PartTaken` | Acknowledges receipt so the arm can finish its handoff. |

The entry photo-gate and the downstream-ready flag answer different questions. An entry detection starts the next **punch** cycle. The ready flag controls when the arm can **place** another puck. Keeping these decisions separate lets the punch run ahead without feeding a busy sorter.

## Punch conveyor

[Inspect the punch networks](../controls/xml/Punch.xml)

| State | Action | Condition for advancing |
| --- | --- | --- |
| 60 | Home the mechanism | Punch reaches the upper limit |
| 0 | Wait at infeed | Start sensor detects a puck |
| 10 | Run the belt forward | End sensor detects the puck |
| 20 | Lower the punch | Lower limit reached |
| 30 | Raise the punch | Upper limit reached |
| 40 | Reverse the belt | Puck returns to pickup |
| 50 | Hold for pickup | Arm clears the station and acknowledges removal |

The belt sensors are active low. The upper and lower limit signals are active high. The controller holds `punch_up` through homing, idle, belt travel, retraction and pickup. Only state 20 commands the downstroke.

The ladder checks transitions in descending state order. When state 10 writes 20, the state 20 transition has already been evaluated in that scan. This prevents a chain of forward transitions in a single pass. Separate networks publish PackML-style Resetting, Idle, Execute and Suspended states for station coordination.

## Pick-and-place arm

[Inspect the arm sequence](../controls/xml/Arm.xml)

| States | Purpose |
| --- | --- |
| 0–2 | Wait for a punched part, approach and lower to pickup height. |
| 3–5 | Engage suction, lift clear and acknowledge pickup. |
| 6–7 | Check sorter readiness, suspend if busy and move to the placement coordinates once clear. |
| 8–9 | Release the puck and retract from the conveyor. |
| 10–11 | Announce part availability and complete the acknowledgment with the sorter. |

For each move, the arm program writes the target and asserts `armGo` once. The bridge raises `armMoving` to acknowledge motion. The controller clears the request and waits for motion to finish. The `moveSent` latch distinguishes a completed move from a command the bridge has yet to accept. A separate `TON_wait` provides settling time. This separation let the team tune dwell without removing motion feedback.

## Color sorting

![Live CODESYS sorter ladder showing the white, blue and red timer branches](../media/sorter.png)

*Live sorter logic at 01:58. Each branch combines a stored color decision with the second-phase flag and the pre-sort photo-gate.*

The initial design counted encoder pulses to select a diverter position. The final run used a timed sequence. The sorter retains the detected color, then uses `photo_presort` as a travel reference. The live ladder shows an off-delay (TOF) followed by an on-delay (TON) for each branch.

| Branch | TOF preset | TON preset | Output |
| --- | ---: | ---: | --- |
| White | 200 ms | 100 ms | `white_piston` |
| Red | 780 ms | 780 ms | `red_piston` |
| Blue | 200 ms | 1,750 ms | `blue_piston` |

The TOF holds its output after the input falls. The TON requires a sustained true input. Adding the presets together would misstate the travel delay. The selected branch sets its piston and clears its color latch. The chute gates (`photo_white`, `photo_red`, `photo_blue`) report occupancy. The sorter withholds readiness until the part clears.

## Diagnosing a stopped line

| Symptom | First checks in the simulation |
| --- | --- |
| Punch waits with a puck at pickup | Compare the punch availability bit with its arm-side mirror. Check suction, lift and the return acknowledgment. |
| Arm waits after issuing a move | Trace `armGo`, the rising and falling edges of `armMoving`, and `moveSent` in order. |
| Arm holds a puck above the line | Compare the sorter ready flag at both controllers. Check for a blocked chute gate before changing arm timing. |
| Puck passes its diverter | Trace the latched color, pre-sort beam, timer outputs and piston request against the animation. |
| Next puck never appears | Check the sorter entry beam separately from the chute sensors and verify the infeed is clear. |

During development, some pucks vibrated at release despite repeated placement coordinates. Unexpected travel time could cause a missed chute detection and leave the line waiting. The team suspected contact behavior in the simulation. A useful follow-up test would log release height, sensor edges and travel time over repeated placements. Candidate improvements include release-dwell tuning, sensor debounce and a timeout that identifies the waiting station. These changes were proposed after testing.

