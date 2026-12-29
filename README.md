# Andres Delascio

Mechanical Engineering Graduate in Milton, Ontario. I design in SOLIDWORKS, check the analysis with FEA and hand calculations, then build and test it. Looking for a first full-time role in the Greater Toronto Area.

**Start here:**

| [Breathing Biofeedback Trainer](https://github.com/AndresDelascio/breathing-biofeedback-trainer) | [Solar + storage concept design](https://github.com/AndresDelascio/solar-bess-conceptual-design) | [Soccer Shot Tracker](https://github.com/AndresDelascio/soccer-shot-tracker-showcase) |
|---|---|---|
| [<img src="assets/breathing-session-window.svg" width="260" alt="Heart rate rising in most guided inhales and falling in the exhales, above the belly movement following the guide, over 60 seconds of a real session">](https://github.com/AndresDelascio/breathing-biofeedback-trainer) | [<img src="assets/solar-E-001-single-line.png" width="260" alt="Sheet E-001, single-line diagram of a 20 MWac solar plant with a 10 MW / 40 MWh battery, load flow in blue and fault current in red">](https://github.com/AndresDelascio/solar-bess-conceptual-design) | [<img src="assets/shot-tracker-kick.jpg" width="260" alt="Video frame of a real kick with the tracked ball path drawn in red and the detected finish circled at the goal">](https://github.com/AndresDelascio/soccer-shot-tracker-showcase) |
| *60 s of one real session on myself (measured, one person).* | *E-001 single-line diagram (AutoCAD). Concept only, not for construction.* | *One real kick, tracked automatically and not corrected by hand.* |

**Background:** Bachelor of Science in Mechanical Engineering (math minor), Southern Illinois University Edwardsville, December 2023, where I also played NCAA Division I soccer. Target roles: mechanical design, manufacturing, automation and robotics, test, or technician work.

**How I work:**

- I set the requirements, the test plan and the acceptance checks first.
- Each repo's README says what was measured, computed or only estimated, and what was not tested.

## Mechanical work

These are in my portfolio, not in a public repo.

- **Soccer rebounder (SOLIDWORKS, SimScale):** measured the rebounder we manufacture and rebuilt it as an 11-body assembly with dimensioned drawings. Static FEA gave 0.878 mm deflection (computed) against a 1.63 mm hand estimate. Peak stresses are mesh-sensitive, so I don't quote them as design stresses.
- **Robotic golf swing test rig (SIUE capstone, team of four):** my own work was the CAD and structural analysis in Autodesk Inventor, the bills of materials, the Arduino/C++ motor code, the wiring, fabrication, prototyping and testing. I coordinated local welding. Three prototypes raised the reported distance from 20 to 75 yd (18 to 69 m). The distances came from different setups, so they are not a like-for-like gain, and trigger positioning is open-loop.
- **Aluminum stage truss (SIUE research co-op):** recreated the CAD of a 520 mm 6061-T6 truss and checked the FEA by hand. My hand calculations of 40.7-42.5 MPa matched the 42.0 MPa FEA chord stress (both computed). The 100.6 MPa joint peak is mesh-dependent, and there is no load rating.

## Projects on GitHub

- **[Breathing Biofeedback Trainer](https://github.com/AndresDelascio/breathing-biofeedback-trainer)** (ESP32, C++, Python): paces breathing and shows breathing rate and heart-rate swing per breath. Working breadboard prototype, 64 automated tests, and a SolidWorks model with two drawing sheets, built by script from nominal dimensions.
  - *Result:* in a 5-minute session on myself (2026-12-09), the breathing rate measured by the belly sensor had a median of 5.4 breaths/min against the 5.5/min guide, and the heart-rate swing per breath a median of 27 bpm. My own beat detector and a steadier setup cut rejected beats from 45% (2026-12-04) to 6%; those are two sessions at different paces, with different sensor settings. Cyclic sighing and power breathing were also recorded, one session each.
  - *Limit:* one person, one session per method. The belt rate has not been checked against manual counts, and the heart-rate swing not against a chest strap or ECG. Not a medical device.
- **[Solar + storage concept design](https://github.com/AndresDelascio/solar-bess-conceptual-design)** (Python, pvlib; AutoCAD, Civil 3D and PVsyst on trial licences): sizing, three A1 sheets (site plan and lidar-based grading plan in Civil 3D, single-line diagram in AutoCAD), load flow and short circuit by hand, an energy model, and seven Blender renders built from the design data. 14 automated tests run on every push.
  - *Result:* 42,773 MWh/yr is modelled; the same plant rebuilt in PVsyst gives 1.3% to 5.9% less.
  - *Limit:* a personal study nobody else has reviewed; concept only, not a buildable design.
- **[Soccer Shot Tracker](https://github.com/AndresDelascio/soccer-shot-tracker-showcase)** (Python, OpenCV): desktop app that reports the outcome, placement and speed of every shot from one phone video.
  - *Result:* on 369 hand-labelled kicks it finds 367 and calls 338 outcomes exactly right (92%) after one setup click.
  - *Limit:* 27 of the 29 videos were used in tuning, so this is not independent accuracy; on the two videos kept out of tuning it found 25 of 25 kicks and called 22 outcomes right, a small sample. Speed has no radar check.
  - 953 automated tests; five other coaches use it. The repo is a write-up; the source is private.
- **[Reaction Pods](https://github.com/AndresDelascio/reaction-pods)** (ESP32, C++): a light panel on a stand that runs six random drill programs for soccer, changed with one button. It is the first piece of a two-pod sprint timing gate, which is designed and simulated but not built. [6-page portfolio (PDF)](https://github.com/AndresDelascio/reaction-pods/blob/main/docs/reaction-pods-portfolio.pdf).
  - *Result:* used in ball drills at a training facility (2026-12-28). On video the panel held its cue timing: 3.000 s average over 42 cues set to 3 s. The sprint pod's firmware passed 8 of 8 serial tests in the Wokwi simulator.
  - *Limit:* the panel shows cues and does not sense the player. No sprint or reaction time has been measured, and the infrared beam has not been built.

  <img src="assets/reaction-pods-one-rep.jpg" width="560" alt="Four frames of one repetition: pass, check the shoulder, receive, touch, with the lit panel on a stand behind">

Status and test counts as of 2026-12-09 (Breathing Biofeedback Trainer: 2026-12-10; Reaction Pods: 2026-12-29); each repo's README is the source.

### Side studies (AI tooling, not engineering work)

- **[Plan Challenge](https://github.com/AndresDelascio/llm-plan-challenge)**: does a second AI reviewer improve a plan before anything is built? Codex against Claude on 12 test plans, graded blind by an AI. Both found every planted blocker, so the test could not separate them. Small and informal.
- **[Claude Context Budget](https://github.com/AndresDelascio/claude-context-budget)**: where my Claude Code usage went, from my own logs (39,275 API calls in 90 sessions). Costs are computed from measured tokens, not a bill.

## Contact

[LinkedIn](https://www.linkedin.com/in/andres-delascio-6b577220a)
