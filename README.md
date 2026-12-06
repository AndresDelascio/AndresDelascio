# Andres Delascio

Mechanical Engineering Graduate in Milton, Ontario. I design in SOLIDWORKS, check the analysis with FEA and hand calculations, then build and test it.

I finished a B.S. in Mechanical Engineering (math minor) at Southern Illinois University Edwardsville in December 2023, where I also played NCAA Division I soccer. I'm looking for a first full-time role in the Greater Toronto Area in mechanical design and drafting, robotics and mechatronics, Python and computer vision, or automation and test.

**How I work:** I set the requirements, the test plan and the acceptance checks, and every change is tested before it goes in. Each project says what was measured, what was computed and what is only estimated.

## Mechanical work

These are in my portfolio, not in a public repo.

- **Soccer rebounder (SOLIDWORKS, SimScale):** measured the rebounder we manufacture and rebuilt it as an 11-body assembly with dimensioned drawings. Static FEA gave 0.878 mm deflection against a 1.63 mm hand estimate. Peak stresses are mesh-sensitive, so I don't quote them as design stresses.
- **Robotic golf swing test rig (SIUE capstone, team of four):** I did the CAD and structural analysis in Autodesk Inventor and programmed the Arduino/C++ stepper state machine. Three prototypes raised the reported distance from 20 to 75 yd. The distances came from different setups, and trigger positioning is open-loop.
- **Aluminum stage truss (SIUE research):** recreated the CAD of a 520 mm 6061-T6 truss and checked the FEA by hand. My calculations of 40.7-42.5 MPa matched the 42.0 MPa FEA chord stress. The 100.6 MPa joint peak is mesh-dependent, and there is no load rating.

## Code on GitHub

- **[Soccer Shot Tracker](https://github.com/AndresDelascio/soccer-shot-tracker-showcase)** (Python, OpenCV): desktop app that reports the outcome, placement and speed of every shot from one phone video. On 369 hand-labelled kicks it finds 367 and calls 338 outcomes exactly right (92%) after one setup click. 27 of the 29 videos were used in tuning, so this is not independent accuracy; on the two videos kept out of tuning it found 25 of 25 kicks and called 22 outcomes right, a small sample. Speed has no radar check. 953 automated tests; five other coaches use it. The repo is a write-up; the source is private.
- **[Solar + storage concept design](https://github.com/AndresDelascio/solar-bess-conceptual-design)** (Python, pvlib; AutoCAD, Civil 3D and PVsyst on trial licences): concept design package for a 20 MWac solar plant with a 10 MW / 40 MWh battery: sizing, three A1 sheets (site plan and lidar-based grading plan in Civil 3D, single-line diagram in AutoCAD), load flow and short circuit by hand, and an energy model. 42,773 MWh/yr is modelled; the same plant rebuilt in PVsyst gives 1.3% to 5.9% less. A personal study nobody else has reviewed; concept only, not a buildable design.
- **[Breathing Biofeedback Trainer](https://github.com/AndresDelascio/breathing-biofeedback-trainer)** (ESP32, C++, Python): paces breathing and shows breathing rate and heart-rate swing per breath. 34 automated tests pass. The firmware was built and flashed to the board on 2026-12-01. The sensors are not soldered yet, so it has run on simulated signals only: nothing has been tested on a sensor or a person. Not a medical device.
- **[Reaction Pods](https://github.com/AndresDelascio/reaction-pods)** (ESP32-C3, C++): two battery-powered pods to time a soccer sprint and run reaction drills. Ongoing: the first pod's firmware passed 8 of 8 serial tests in the Wokwi simulator; the latest firmware edits still need that run repeated. No hardware is built yet, so every number is simulated or calculated, not measured.

### Side studies

- **[Plan Challenge](https://github.com/AndresDelascio/llm-plan-challenge)**: does a second AI reviewer improve a plan before anything is built? Codex against Claude on 12 test plans, graded blind by an AI. Both found every planted blocker, so the test could not separate them. Small and informal.
- **[Claude Context Budget](https://github.com/AndresDelascio/claude-context-budget)**: where my Claude Code usage went, from my own logs (39,275 API calls in 90 sessions). Costs are computed from measured tokens, not a bill.

## Contact

[LinkedIn](https://www.linkedin.com/in/andres-delascio-6b577220a)
