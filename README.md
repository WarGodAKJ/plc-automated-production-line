# PLC Automated Production Line

Three CODESYS SoftPLCs coordinate a punch, a pick-and-place arm and a color sorter over OPC UA. The line processed **10 pucks in 237 seconds with zero operator interventions** in ProtoTwin, finishing **43 seconds faster** than the serial run.

[Watch the full run (MP4, 4:03)](https://raw.githubusercontent.com/WarGodAKJ/plc-automated-production-line/main/media/10-pucks.mp4) · [Control sequence](docs/controls.md) · [Performance analysis](docs/performance.md) · [CODESYS files](controls/)

[![At 1:42 the red puck reaches the press. At 1:58 the arm places it on the sorter. At 2:03 the next white puck reaches the press while the red puck moves down the sorting belt.](media/cycle.png)](https://raw.githubusercontent.com/WarGodAKJ/plc-automated-production-line/main/media/10-pucks.mp4)

## Where the 43 seconds went

The serial line waited for a puck to reach its chute before loading the next one. By then the punch had been idle for the entire sorting cycle.

We moved the loading trigger to the sorter's **entry photo-gate**. When the arm places a puck on the belt and breaks the beam at `Sort_IO.photo_input`, the next puck enters the punch station. The punch can start work while the sorter finishes the previous part. The arm still waits for the sorter to report that it can accept another puck.

| Scored run | 10-puck time | Interventions | Batch throughput |
| --- | ---: | ---: | ---: |
| Serial loading | 280 s | 0 | 2.14 pucks/min |
| Overlapping cycles | **237 s** | **0** | **2.53 pucks/min** |

That cut batch time by **15.4%** and increased throughput by **18.1%**. The team placed **second** in the course competition. [See the cycle times, Little's Law calculation and timing assumptions.](docs/performance.md)

## Follow a puck through the line

<img align="right" width="36%" src="media/sequence.gif" alt="Accelerated replay of the arm transferring a red puck and the next puck entering the press">

**1 · Punch**  
A seven-state sequence advances the conveyor, checks the press limits and returns the puck for pickup. A raised-punch interlock keeps the tool clear during transport.

**2 · Transfer**  
A twelve-state arm sequence controls approach, suction, lift and release. The controller checks motion feedback before stepping forward. It acknowledges pickup once the arm clears the punch station.

**3 · Sort**  
The color reading selects a white, red or blue diverter. Timers align the piston stroke with belt travel. Chute photo-gates track discharge and keep the sorter busy until the part clears.

<br clear="right">

## My role

I worked across all three stations, from programming and troubleshooting ladder logic to configuring OPC UA communication. During integration, I traced signals between controllers and checked the simulated equipment against the live logic to diagnose stalled handoffs.

## Explore the engineering

- [Station logic and OPC UA handshakes](docs/controls.md) covers signal ownership, state transitions, timing and troubleshooting.
- [Performance analysis](docs/performance.md) compares both scored attempts and separates measured results from the tuning estimate.
- [Project files and setup](controls/README.md) explains the native CODESYS projects, earlier PLCopen XML exports and simulation dependencies.
- [Demo recording](media/10-pucks.mp4) shows the live sorter ladder alongside the line. The silent copy retains the full recording duration. The timed run occupies 3:57 of the 4:03 capture.

## Acknowledgments

Thanks to Aaron, Palak and Jungmin for their collaboration on System C, our IE/ME 497 team project.

