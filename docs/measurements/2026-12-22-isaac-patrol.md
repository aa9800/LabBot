# Isaac Sim patrol lap, 2026-12-22

One lap of the 23-point patrol route in the virtual lab, run with [`isaac_patrol_route_test.py`](../../robot-sim/isaac_project/isaac_patrol_route_test.py).

| Item | Result |
| --- | --- |
| Distance between start and stop | 0.161 m (the test fails above 0.30 m) |
| Lap length | 4,302 ticks at 60 Hz, 71.7 s of simulated time |
| Runs | 3 of 3 passed with the same numbers |
| Isaac Sim | 5.1.0, headless, Ubuntu, RTX 5070 Ti Laptop GPU |

![Recorded path of the lap over a top view of the lab](../screenshots/isaac-sim-patrol-lap.jpg)

The path in the picture is in [`2026-12-22-isaac-patrol-lap.json`](2026-12-22-isaac-patrol-lap.json). It comes from a fourth run that used the same controller and route and also logged the position every 6 ticks; it ended after the same number of ticks at the same distance.

## What this does not show

- The simulated robot is kinematic: the program sets its position directly. Wheel slip, friction and motor response are not simulated.
- The controller reads the exact simulated position, so this is not a localization result.
- The runs are repeats of one deterministic program, not independent trials.
- NVIDIA's online decoration props were turned off (`LABKEEPER_SIMREADY_DETAILS=0`, the test's default).
- The real robot was not part of this run.
