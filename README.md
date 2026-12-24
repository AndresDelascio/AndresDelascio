# Andres Delascio

Mechanical Engineering Graduate in Milton, Ontario. I design in SOLIDWORKS, check the analysis with FEA and hand calculations, then build and test it. Looking for a first full-time role in the Greater Toronto Area.

**Start here:**

| [Soccer Shot Tracker](https://github.com/AndresDelascio/soccer-shot-tracker-showcase) | [Solar + storage concept design](https://github.com/AndresDelascio/solar-bess-conceptual-design) | [Breathing Biofeedback Trainer](https://github.com/AndresDelascio/breathing-biofeedback-trainer) |
|---|---|---|
| [<img src="assets/shot-tracker-kick.jpg" width="260" alt="Video frame of a real kick with the tracked ball path drawn in red and the detected finish circled at the goal">](https://github.com/AndresDelascio/soccer-shot-tracker-showcase) | [<img src="assets/solar-E-001-single-line.png" width="260" alt="Sheet E-001, single-line diagram of a 20 MWac solar plant with a 10 MW / 40 MWh battery, load flow in blue and fault current in red">](https://github.com/AndresDelascio/solar-bess-conceptual-design) | [<img src="assets/breathing-session-window.svg" width="260" alt="Heart rate rising in most guided inhales and falling in the exhales, above the belly movement following the guide, over 60 seconds of a real session">](https://github.com/AndresDelascio/breathing-biofeedback-trainer) |
| *One real kick, tracked automatically and not corrected by hand.* | *E-001 single-line diagram (AutoCAD). Concept only, not for construction.* | *60 s of one real session on myself (measured, one person).* |

**Background:** Bachelor of Science in Mechanical Engineering (math minor), Southern Illinois University Edwardsville, December 2023, where I also played NCAA Division I soccer. Target roles: mechanical design and drafting, robotics and mechatronics, Python and computer vision, or automation and test.

**How I work:**

- I set the requirements, the test plan and the acceptance checks first.
- Each README says what was tested and what was not.
- Each project says what was measured, what was computed and what is only estimated; the counts and limits are in each repo's README.

## Mechanical work

These are in my portfolio, not in a public repo.

- **Soccer rebounder (SOLIDWORKS, SimScale):** measured the rebounder we manufacture and rebuilt it as an 11-body assembly with dimensioned drawings. Static FEA gave 0.878 mm deflection (computed) against a 1.63 mm hand estimate. Peak stresses are mesh-sensitive, so I don't quote them as design stresses.
- **Robotic golf swing test rig (SIUE capstone, team of four):** I did the CAD and structural analysis in Autodesk Inventor and programmed the Arduino/C++ stepper state machine. Three prototypes raised the reported distance from 20 to 75 yd (18 to 69 m). The distances came from different setups, so they are not a like-for-like gain, and trigger positioning is open-loop.
- **Aluminum stage truss (SIUE research):** recreated the CAD of a 520 mm 6061-T6 truss and checked the FEA by hand. My hand calculations of 40.7-42.5 MPa matched the 42.0 MPa FEA chord stress (both computed). The 100.6 MPa joint peak is mesh-dependent, and there is no load rating.

## Code on GitHub

| Project | What it is | Evidence | Status |
|---|---|---|---|
| [Soccer Shot Tracker](https://github.com/AndresDelascio/soccer-shot-tracker-showcase) | Shot analysis from one phone video (Python, OpenCV) | Measured against 369 hand-labelled kicks | Working app; source private, repo is a write-up |
| [Solar + storage concept design](https://github.com/AndresDelascio/solar-bess-conceptual-design) | 20 MWac solar + 10 MW / 40 MWh battery package | Modelled and hand-calculated | Concept only, not reviewed by anyone else |
| [Breathing Biofeedback Trainer](https://github.com/AndresDelascio/breathing-biofeedback-trainer) | Breathing pacer with heart-rate feedback (ESP32, Python) | Measured on myself, three breathing methods | Breadboard prototype |
| [Reaction Pods](https://github.com/AndresDelascio/reaction-pods) | Sprint-timing and reaction-drill pods (ESP32-C3) | Simulated and calculated; lights tested on real hardware | First hardware test run; pods not built |

- **[Soccer Shot Tracker](https://github.com/AndresDelascio/soccer-shot-tracker-showcase)** (Python, OpenCV): desktop app that reports the outcome, placement and speed of every shot from one phone video.
  - *Result:* on 369 hand-labelled kicks it finds 367 and calls 338 outcomes exactly right (92%) after one setup click.
  - *Limit:* 27 of the 29 videos were used in tuning, so this is not independent accuracy; on the two videos kept out of tuning it found 25 of 25 kicks and called 22 outcomes right, a small sample. Speed has no radar check.
  - 953 automated tests; five other coaches use it. The repo is a write-up; the source is private.
- **[Solar + storage concept design](https://github.com/AndresDelascio/solar-bess-conceptual-design)** (Python, pvlib; AutoCAD, Civil 3D and PVsyst on trial licences): sizing, three A1 sheets (site plan and lidar-based grading plan in Civil 3D, single-line diagram in AutoCAD), load flow and short circuit by hand, an energy model, and seven Blender renders built from the design data. 12 automated tests run on every push.
  - *Result:* 42,773 MWh/yr is modelled; the same plant rebuilt in PVsyst gives 1.3% to 5.9% less.
  - *Limit:* a personal study nobody else has reviewed; concept only, not a buildable design.
- **[Breathing Biofeedback Trainer](https://github.com/AndresDelascio/breathing-biofeedback-trainer)** (ESP32, C++, Python): paces breathing and shows breathing rate and heart-rate swing per breath. Firmware flashed to the ESP32; the ESP32 and both sensors are wired on a breadboard. 64 automated tests pass.
  - *Result:* in a 5-minute session on myself (2026-12-09), the breathing rate measured by the belly sensor had a median of 5.4 breaths/min against the 5.5/min guide, and the heart-rate swing per breath a median of 27 bpm. The app rejected 6% of detected beats, against 45% in a 2026-12-04 session with the library beat detector; those are separate sessions at different paces, and the sensor settings changed along with the detector. Cyclic sighing and power breathing were also recorded, one session each.
  - *Limit:* one person, one session per method. The belt rate has not been checked against manual counts, and the heart-rate swing not against a chest strap or ECG. Not a medical device.
- **[Reaction Pods](https://github.com/AndresDelascio/reaction-pods)** (ESP32-C3, C++): two battery-powered pods to time a soccer sprint and run reaction drills.
  - *Result:* the first pod's firmware passed 8 of 8 serial tests in the Wokwi simulator. First hardware test (2026-12-11): an 8×8 LED panel ran the colour and arrow drills on an ESP32 dev board.
  - *Limit:* firmware edits made after the simulator run have not been re-tested. The hardware test covers the lights only: no beam, no sensors, no timing. The two pods are not built yet, so every timing number is simulated or calculated, not measured.

Status and test counts as of 2026-12-09 (Breathing Biofeedback Trainer: 2026-12-10; Reaction Pods: 2026-12-14); each repo's README is the source.

### Side studies (AI tooling, not engineering work)

- **[Plan Challenge](https://github.com/AndresDelascio/llm-plan-challenge)**: does a second AI reviewer improve a plan before anything is built? Codex against Claude on 12 test plans, graded blind by an AI. Both found every planted blocker, so the test could not separate them. Small and informal.
- **[Claude Context Budget](https://github.com/AndresDelascio/claude-context-budget)**: where my Claude Code usage went, from my own logs (39,275 API calls in 90 sessions). Costs are computed from measured tokens, not a bill.

## Contact

[LinkedIn](https://www.linkedin.com/in/andres-delascio-6b577220a)
