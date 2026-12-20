# Real-time robot arm with BLDC drives

Six-axis robot arm as a research platform, developed from scratch, from the mechanics to the operator GUI.

**[CAD in Onshape](https://cad.onshape.com/documents/cd1ea15e5c158db2ad62771b/w/ca3c8c5dbd7650aa0ac06273/e/69821d80e21d0a495c75f831)** | **[Assembly guide](documentation_de/robotarm_docs.pdf#page=183)** (German, appendix B of the [project report](documentation_de/robotarm_docs.pdf)) | [Build your own](#build-your-own)

<p align="center">
  <img width="560" src="assets/random_moves.gif" alt="The arm moving between random poses">
</p>

## Hardware

<img align="right" width="300" src="assets/cad_to_real.gif" alt="The CAD model fading into a photo of the real arm in the same pose">

From the [Onshape model](https://cad.onshape.com/documents/cd1ea15e5c158db2ad62771b/w/ca3c8c5dbd7650aa0ac06273/e/69821d80e21d0a495c75f831) to the real arm, in the same pose. The [3D model](assets/robotarm.stl) opens in GitHub's viewer and can be turned around.

- 6 axes of 3D-printed PETG parts plus standard components
- BLDC motors on low-backlash belt drives
- Wrist built as a belt differential
- 700 mm reach, 1.0 kg payload
- Absolute encoders on every output, no homing after power-on
- Hardware cost about 2000 €

<br clear="right">

<details>
<summary>Axes, ranges and drives</summary>

| Axis | Joint | Range | Reduction | Motor |
|---|---|---|---|---|
| 1 | Base rotation | ±175° | 6 | LA8308 |
| 2 | Shoulder | -160° to +20° | 30 | LA8308 |
| 3 | Elbow | -120° to +133° | 11.45 | LA8308 |
| 4 | Forearm rotation | ±170° | 4 | LA8308 |
| 5 | Wrist pitch | -114° to +115° | 6 (differential) | 2x MN5008 |
| 6 | Flange rotation | ±175° | 6 (differential) | 2x MN5008 |

Each motor runs on an mjbots moteus r4.11 driver. The mass moved by axis 2 is 6.41 kg.

</details>

## Control and operating modes

- Real-time control at 500 Hz
- Access down to the torque of every motor

### Jogging

Joint by joint, or the TCP in Cartesian space along the base or the tool frame. The TCP follows a twist command, jerk-limited.

<table>
  <tr>
    <th width="50%">Tool frame, x and z</th>
    <th width="50%">Tool frame, y</th>
  </tr>
  <tr>
    <td><img src="assets/cartesian_jogging.gif" alt="Jogging the TCP along the x and z axes of the tool"></td>
    <td><img src="assets/cartesian_jogging_y.gif" alt="Jogging the TCP along the y axis of the tool"></td>
  </tr>
</table>

### Compliant modes

The controllers command the motor torques directly, so the arm can give way instead of holding its position stiffly.

<table>
  <tr>
    <th width="50%">Cartesian impedance</th>
    <th width="50%">Gravity compensation</th>
  </tr>
  <tr>
    <td><img src="assets/cartesian_impedance.gif" alt="Pushing the arm away from a pose it holds like a spring"></td>
    <td><img src="assets/gravity_compensation.gif" alt="Guiding the arm by hand"></td>
  </tr>
  <tr>
    <td>Holds a pose like a spring with adjustable Cartesian stiffness. <sub>1.5x speed</sub></td>
    <td>The arm floats and can be guided by hand, for example to teach poses. <sub>3x speed</sub></td>
  </tr>
</table>

## Control stack and software

<img align="right" width="300" src="assets/tip_around_the_world.gif" alt="The tool tip stays on the bottle cap while the arm reorients around it">

- ROS 2 Jazzy with `ros2_control` on a PREEMPT_RT Linux PC
- CAN-FD to the motor drivers
- MoveIt 2 for path and multi-point planning: collision-free paths with OMPL, PTP and LIN moves with Pilz
- Jerk-limited motions with blending
- Teach-in and programs through the operator GUI
- Only goals cross the network, so network delays never reach the control loop

On the right: the program `tip_around_demo` from the screenshot below. The tool tip stays on the bottle cap while the wrist swings around it. <sub>3x speed</sub>

<br clear="right">

### Operator GUI

<table>
  <tr>
    <th width="50%">Manual mode and monitor</th>
    <th width="50%">Programming</th>
  </tr>
  <tr>
    <td><a href="assets/gui_manual_monitor.png"><img src="assets/gui_manual_monitor.png" alt="GUI with Cartesian jog control and live plots of all six joints"></a></td>
    <td><a href="assets/gui_program.png"><img src="assets/gui_program.png" alt="GUI with taught goals and a program of PTP and LIN steps"></a></td>
  </tr>
  <tr>
    <td>Jogging in joint or Cartesian space, position or compliant, with live plots of position, speed and torque per joint.</td>
    <td>Teach goals, chain them into programs with motion type, blend radius, speed and offset, then plan and run.</td>
  </tr>
</table>

## Simulation

<img align="right" width="380" src="assets/digital_twin.jpg" alt="The digital twin with its joint frames">

- Physics simulation in MuJoCo (1 kHz)
- Digital twin of the hardware
- The whole software stack runs against the simulation, same controllers and interfaces
- The model is generated from the URDF on every start

<br clear="right">

## Model-based control

The drives get the torque the motion needs as feedforward, so the position loops only correct what the model misses. The model has three parts:

| Part | Where it comes from | Compensates |
|---|---|---|
| Inverse dynamics | masses and inertias from the CAD model, exported to the URDF; recursive Newton-Euler in [`robotarm_rbd`](https://github.com/ruben01egle/robotarm_description), written from scratch | gravity, inertia, Coriolis and centrifugal torques |
| Friction | identified per axis in speed sweeps and fitted as Coulomb plus viscous friction | friction of each actuator, mapped through the belt and differential transmissions |
| Torque ripple | learned online in the real-time loop, per motor, as a function of rotor angle and load | the cogging and torque ripple of the BLDC motors (orders 20 and 40 on the LA8308, 14 and 28 on the MN5008) |

Kinematics, dynamics, limits and collision geometry all come from one URDF exported from the CAD, so the controllers, MoveIt and the simulation share one model. Details: [friction compensation](https://github.com/ruben01egle/robotarm_firmware_lnx/blob/main/src/moteus_interface/README.md#friction-compensation), [identification runs](https://github.com/ruben01egle/robotarm_firmware_lnx/blob/main/docs/identification/README.md), [torque ripple learner](https://github.com/ruben01egle/robotarm_firmware_lnx/blob/main/docs/LMS.md).

## Build your own

Everything needed to build the arm again:

| | |
|---|---|
| CAD | [Onshape document](https://cad.onshape.com/documents/cd1ea15e5c158db2ad62771b/w/ca3c8c5dbd7650aa0ac06273/e/69821d80e21d0a495c75f831), [3D model](assets/robotarm.stl) |
| Parts list | [appendix A of the report](documentation_de/robotarm_docs.pdf#page=180) |
| Assembly guide | [appendix B](documentation_de/robotarm_docs.pdf#page=183), every step with the parts it needs |
| Operating manual | [appendix C](documentation_de/robotarm_docs.pdf#page=212) |
| Motor driver setup | [moteus configuration](https://github.com/ruben01egle/robotarm_firmware_lnx/blob/main/docs/motor_cfg/README.md) for all six drivers |
| Real-time PC | [PREEMPT_RT setup](https://github.com/ruben01egle/robotarm_firmware_lnx/blob/main/docs/REALTIME_SETUP.md): kernel, BIOS, Docker |
| Cost | about 2000 € for the hardware, depending on suppliers and import prices |

The report is in German.

## Project

<img align="right" width="220" src="assets/robotarm_upright_wsamuel.jpg" alt="Samuel next to the arm stretched upright">

| | |
|---|---|
| Type | two consecutive project theses at Hochschule Karlsruhe |
| Duration | 1 year (winter 2025/26 and summer 2026) |
| Supervisor | Prof. Dr.-Ing. Tobias Baas |
| Team | Ruben Egle, Samuel Wütherich (M.Sc. Robotics and AI in Production) |

The first thesis built the three main axes and a basic motion control, the second completed the arm to six axes and added motion planning in ROS 2.

<br clear="right">

## Repositories

<p align="center">
  <img width="560" src="assets/system_topology.svg" alt="System topology: high-level PC, real-time PC and motor drivers">
</p>

Three levels: the high-level PC plans and runs the GUI, the real-time PC runs the control loop, and the moteus drivers control current, speed and position of each motor at 20 kHz. The real-time PC exchanges setpoints and states with the drivers over CAN-FD every 2 ms.

| Repository | Runs on | Contents |
|---|---|---|
| [robotarm_firmware_lnx](https://github.com/ruben01egle/robotarm_firmware_lnx) | RT PC | `ros2_control` hardware plugin for moteus, controllers, mode manager, MuJoCo simulation, RT setup guide |
| [robotarm_core](https://github.com/ruben01egle/robotarm_core) | High-level PC | control center, operator GUI, MoveIt 2 config, motion server, trajectory smoothing |
| [robotarm_description](https://github.com/ruben01egle/robotarm_description) | both | URDF exported from the CAD, kinematics and dynamics library `robotarm_rbd` |
| [robotarm_interface](https://github.com/ruben01egle/robotarm_interface) | both | messages, services and actions shared by both sides |

<details>
<summary>Getting started</summary>

```bash
git submodule update --init --recursive
```

Each side is a colcon workspace with its own devcontainer. On the RT PC:

```bash
cd robotarm_firmware_lnx
colcon build --symlink-install && source install/setup.bash
ros2 launch robotarm_mujoco sim.launch.py                  # simulation
ros2 launch robotarm_bringup robotarm_hardware.launch.py   # real arm
```

On the high-level PC (MoveIt, motion server, RViz, GUI):

```bash
cd robotarm_core
colcon build --symlink-install && source install/setup.bash
ros2 launch robot_bringup launch_robot.py
```

The real arm needs a real-time tuned host, see [REALTIME_SETUP.md](https://github.com/ruben01egle/robotarm_firmware_lnx/blob/main/docs/REALTIME_SETUP.md).

</details>

## Documentation

- [Project report](documentation_de/robotarm_docs.pdf) (German, 224 pages): concept, drive sizing, mechanical design, electronics, control, safety, commissioning
- [robotarm_firmware_lnx](https://github.com/ruben01egle/robotarm_firmware_lnx/blob/main/README.md): controllers, bring-up, moteus interface
- [MoveIt config](https://github.com/ruben01egle/robotarm_core/blob/main/src/robotarm_moveit_config/README.md) and [motion programs](https://github.com/ruben01egle/robotarm_core/blob/main/src/robotarm_motion/README.md)

<br>

<p align="center"><sub>Hochschule Karlsruhe | Faculty of Mechanical Engineering and Mechatronics<br>
<a href="https://github.com/ruben01egle/robotarm_core">robotarm_core</a> and <a href="https://github.com/ruben01egle/robotarm_firmware_lnx">robotarm_firmware_lnx</a> are MIT licensed</sub></p>
