# Learning Robot Arm

<img src="imagenes/portada_brazo.jpg" width="100%" alt="learning-robot-arm, Joel Reyes García. The simulated arm carries the cube to the goal">

**English** | [Español](README.es.md)

**An arm that learns to pick up an object and put it in place.** It sees with its own convolutional network, decides with a network trained by imitation, and corrects by millimeters using what it learned from its own attempts.

**In progress:** v1 delivered (December 7, 2026) · v2 in development

[Live simulation](https://brazo-robot.jowlab.com/) · [Slides (PDF, in Spanish)](presentacion/presentacion_brazo.pdf) · [Running it](#running-it)

<table>
<tr>
<td width="50%"><img src="imagenes/simulacion.webp" alt="In simulation, the network takes the cube to the goal"></td>
<td width="50%"><img src="imagenes/brazo_real.webp" alt="On the real arm, seen from above, the network picks up the cube and takes it to the goal"></td>
</tr>
<tr>
<td align="center">Simulation</td>
<td align="center">Real arm, from its own camera</td>
</tr>
</table>

## Results

The same 300 cases, held out from training, for a hand-written rule-based algorithm and for the networks. **All in simulation.** “In place” means less than 8.5 mm from the center of the goal.

| | Algorithm | Networks |
|---|---:|---:|
| Cubes in place | 299 of 300 | **300 of 300** |
| On the first try | 66% | **83%** |
| Average time | 10.9 s | **8.0 s** |
| Placement error | 3.1 mm | **1.7 mm** |
| In place, with very loose gears (4°) | 275 of 300 | **300 of 300** |

The first four rows use 1.5° of gear play. Full table in [`comparacion.txt`](https://github.com/Jowl0/learning-robot-arm/blob/v1/ia/decision/comparacion.txt) (in Spanish).

### Which part of the AI makes the difference

<picture>
<source media="(prefers-color-scheme: dark)" srcset="imagenes/mejora_oscuro_en.svg">
<img src="imagenes/mejora_claro_en.svg" width="560" alt="On the first try: rules 66%, imitation 70%, imitation with DAgger 69%, DAgger with corrections 83%">
</picture>

Imitating the teacher matches the teacher but does not beat it. DAgger did not change the result in this test. The jump comes from the **corrections learned** from the arm's own attempts (the `toma` and `deja` networks).

### Tested in simulation and on the real arm

| | Simulation | Real arm |
|---|---|---|
| Picking and placing the cube with the networks | 300 of 300 | Succeeded in several isolated trials; success rate not measured |
| Seeing the cube with ArUco markers | yes | yes, with the phone camera |
| Seeing objects without markers (`Ojo`) | finds 98%, 1.3 mm error | v1 fails: it mistakes the cables for the object |
| Rotating and picking up a triangle | 91% on the first try | not tested |

On the real arm, the main problem is aiming: the base has play when it rotates.

## How it works

<picture>
<source media="(prefers-color-scheme: dark)" srcset="imagenes/redes_oscuro_en.svg">
<img src="imagenes/redes_claro_en.svg" width="560" alt="The photo goes into Ojo; its output goes to decide, then to toma and deja, and from there to the command that moves the servos">
</picture>

The networks keep their Spanish names in the code:

- **See.** `Ojo` (“eye”) separates the object from the background, without markers. With ArUco markers, the position comes straight from them.
- **Decide.** `decide` chooses what to do from 23 inputs: what it saw, the gripper button and what the arm reports.
- **Correct.** `toma` (“pick”) and `deja` (“place”) say how many millimeters to shift the gripper to make up for loose gears and delays.
- **Triangles.** At certain rotations they slip. An evolutionary algorithm (cross-entropy method) found a 5-number maneuver that lines them up before grasping: from 52% to 91% on the first try.

The networks are trained in PyTorch. Inference is written from scratch in Rust ([`red.rs`](simulador/src/red.rs), [`ojo.rs`](simulador/src/ojo.rs)).

## Data and training

All the data is generated in a custom simulator (Rust + MuJoCo), with no manual labeling: a rule-based teacher records the correct answer.

- **1,034,996 labeled decisions** from 10,500 episodes.
- **29,664 pick and place attempts**: situation, correction used and outcome.
- **Simulated photos** of varied objects, with their outlines.

The simulation includes gear play, lost or late WiFi packets, and camera noise and delay.

## Running it

Linux or macOS; on Windows, WSL. You need [Rust](https://rustup.rs), a C compiler and Python 3.10 or newer.

```bash
git clone https://github.com/Jowl0/learning-robot-arm.git
cd learning-robot-arm

# MuJoCo 4.0.1 (Linux x86_64; for other systems, see its downloads)
curl -LO https://github.com/google-deepmind/mujoco/releases/download/4.0.1/mujoco-4.0.1-linux-x86_64.tar.gz
tar xzf mujoco-4.0.1-linux-x86_64.tar.gz
export MUJOCO_DIR=$PWD/mujoco-4.0.1

# Build, then compare the networks with the algorithm (about 6 minutes on a Ryzen 5 5600H)
(cd simulador && cargo build --release)
simulador/target/release/red compara ia/decision/red.bin
```

The trained networks are included in the repository. To train them again:

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python ia/decision/entrena.py   # decide, toma and deja
python ia/vision/vision.py      # Ojo
```

## The platform

Custom 3D-printed design: 5 servos, an ESP32 that drives them over WiFi, and a phone overhead as the camera.

| Folder | What is in it |
|---|---|
| [`ia/`](ia) | Network training and vision (Python) |
| [`simulador/`](simulador) | Physics, teacher, algorithm, evolution and inference (Rust) |
| [`firmware_esp32/`](firmware_esp32) | Servo control (C++). Instructions in [`LEEME.md`](firmware_esp32/brazo/LEEME.md) (in Spanish) |
| [`piezas_3d/`](piezas_3d) | Arm and arena parts (OpenSCAD) |
| [`presentacion/`](presentacion) | Project slides (LaTeX, in Spanish) |

## In progress (v2)

The numbers above are from the [`v1`](https://github.com/Jowl0/learning-robot-arm/tree/v1) tag. The live simulation already uses newer networks.

- [ ] Assemble the new base, already printed, and measure how much it reduces the play.
- [ ] Publish the networks trained with the effect of the cables.
- [ ] Retrain `Ojo` with what was seen in real video and test it on a new recording.
- [ ] Measure the success rate on the real arm.
- [ ] Local panel to control the real arm.

## Authorship

Developed by Joel Reyes García. Final project for Fundamentals of Artificial Intelligence, ESFM (IPN), 2026, submitted as a team with Rodrigo Sosa Mendoza.

[MIT](LICENSE) license.
