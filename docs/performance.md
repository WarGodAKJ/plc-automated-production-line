# Measuring the line

[Project overview](../README.md) · [Control sequence](controls.md)

## Two scored attempts

The team score sheet records ten pucks in each attempt. Makespan **T** is the elapsed time for the batch. The score adds 60 seconds per manual intervention **M**.

```text
Score = T + 60 × M
```

| Loading rule | T | M | Score | Time per output, T/10 | Throughput, 600/T |
| --- | ---: | ---: | ---: | ---: | ---: |
| Wait for completion | 280 s | 0 | 280 s | 28.0 s | 2.143 pucks/min |
| Start the next part at sorter entry | 237 s | 0 | 237 s | 23.7 s | 2.532 pucks/min |

- **Time saved** = 280 − 237 = **43 s** per batch.
- **Makespan reduction** = 43 / 280 = **15.36%**.
- **Throughput gain** = (280 / 237 − 1) × 100 = **18.14%**.

The gains differ because throughput is inversely proportional to batch time. Both runs had zero interventions, so the full score improvement came from elapsed time.

## Cycle time and work in process

At 02:03 in the [recording](../media/10-pucks.mp4), the white puck is already at the punch while the preceding red puck travels on the sorter. That overlap explains how the line can average **23.7 seconds per completed puck** even when a single puck spends longer in the system.

Little's Law relates average work in process (WIP), throughput (TH) and average time in the system (W).

```text
WIP = TH × W
TH  = 10 / 237 = 0.04219 pucks/s
```

The final presentation uses 30 seconds as the nominal single-puck time for the recorded run. The score sheet lists 28 seconds for both attempts. These inputs give different estimates.

| Assumed time in system | Calculation | Estimated WIP |
| --- | --- | ---: |
| 30 s, presentation | 0.04219 × 30 | 1.27 pucks |
| 28 s, score sheet | 0.04219 × 28 | 1.18 pucks |

The serial rule allows one puck at a time. Both estimates are consistent with overlapping work. A ten-part batch includes startup and drain time, and the records lack individual entry and exit timestamps. Treat these WIP values as estimates. A follow-up run could log each part's arrival and discharge to measure mean residence time directly.

## Arm timing and the baseline

The arm serves both conveyors. Every pickup, lift, transfer and release occupies the same resource. The team identified post-motion settling as an opportunity to shorten that sequence while retaining the motion acknowledgment.

The final presentation compares a **30 s** nominal cycle with a **28 s** tuned cycle after reducing `TON_wait`. That is **2 s per cycle**, or **6.7%**. The presentation projects **217 s** for ten pucks if every saved second reduces batch time. Overlapping work can absorb some of that saving. The fastest scored result remains **237 s**.

The presentation's **21%** reduction compares 237 s with an estimated 300 s serial run (10 × 30 s). The project overview uses the observed 280 s baseline for a like-for-like comparison.

## Evidence

- *IE/ME 497, Project 3, System Optimization, Team C*, table A3 and final standing. Source for the scored times, interventions, recorded cycle values and placing.
- *IE 497 Project 3, System C (Final)*, slides 3–4 and 9–11. Source for the entry trigger, configuration changes, timing model and limitations.
- [Ten-puck run](../media/10-pucks.mp4). The screen capture includes a few seconds outside the scored interval.

The original course documents include private team contact information and are omitted from the public repository.

