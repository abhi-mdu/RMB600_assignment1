# Assignment 1 — 2D Forward Kinematics (RMB600)

---
title: "Assignment 1 — 2D Forward Kinematics (RMB600)"
author: "Abhishek Kumar (Masters in Robotics and Automation)\nHogskolan Väst, Trollhättan, Sweden\nabhishek.kumar@student.hv.se"
date: 2025-12-15
---

\begin{titlepage}
\centering
{\LARGE Assignment 1 — 2D Forward Kinematics (RMB600) \par}
\vspace{1.5cm}
{\Large Submitted by: \textbf{Abhishek Kumar} \par}
{\large Masters in Robotics and Automation \par}
{\large Hogskolan Väst, Trollhättan, Sweden \par}
{\small abhishek.kumar@student.hv.se \par}
\vspace{2cm}
{\large Date: 2025-12-15 \par}
\vfill
\end{titlepage}


## Problem

The assignment asks to implement 2D forward kinematics and supporting utilities in MATLAB. Tasks include:

- (Basic)
  - Create a function to return a 3x3 homogeneous transform for translation (a,b) and rotation w.
  - Plot 2D frames.
  - Plot a 2D robot with at least three links.
- (Advanced)
  - Animate robot by moving joints.
  - Generalize the robot plotting to N links.
  - Move the robot end-effector along a straight line.

## Approach and design

This submission provides a small, modular MATLAB/Octave project under the `assignment1/` folder. The code favors clarity and reusability:

- `transform2d.m` — returns a 3x3 homogeneous transform for a translation (a,b) and rotation w (radians).
- `plotFrame.m` — draws a 2D coordinate frame (origin, x-axis in red, y-axis in green) for a given homogeneous transform.
- `plotRobotNLinks.m` — plots an N-link planar robot. It multiplies transforms sequentially and plots links and optional local frames.
- `fk_pos.m` — computes forward kinematics (end-effector position) by composing transforms.
- `demo_basic.m` — demonstrates a 3-link robot and example usage of `transform2d`.
- `animate_joints.m` — interpolates between start and end joint configurations and animates the robot.
- `move_along_line.m` — moves the end-effector along a straight line by solving a simple numerical inverse kinematics problem (one target at a time) via `fminsearch`.

Design notes and choices:
- Link transforms are built as a rotation about the joint followed by a translation along the local x-axis by the link length.
- `move_along_line` uses `fminsearch` to solve for joint angles per target point; this is simple and generally works for small robots, but can get stuck in local minima or fail for unreachable targets. For more robust IK implement an analytical solution (for 2 or 3 links) or a Jacobian-based iterative solver.
- The plotting routines are compatible with Octave and MATLAB standard plotting calls.

## How to run (MATLAB Online / MATLAB / Octave)

1. Upload `assignment1.zip` to MATLAB Drive (or unzip locally) and change directory to the `assignment1` folder.

2. Run the basic demo:

```matlab
demo_basic
```

3. Animate joints (example):

```matlab
linkLengths = [1 0.8 0.6];
q0 = [0 0 0];
q1 = [pi/4, -pi/6, pi/8];
animate_joints(linkLengths, q0, q1, 80);
```

4. Move end-effector along a line (example):

```matlab
linkLengths = [1 0.8 0.6];
q0 = [0 0 0];
pStart = [1.2; 0.1];
pEnd   = [0.4; 0.7];
move_along_line(linkLengths, q0, pStart, pEnd, 60);
```

Notes on running in Octave
- Install Octave if needed: `sudo apt install octave`.
- Graphics rendering and optimizer behavior in Octave can differ slightly from MATLAB; for exact MATLAB behavior use MATLAB Online.

## Files in this submission

- `transform2d.m`
- `plotFrame.m`
- `plotRobotNLinks.m`
- `fk_pos.m`
- `demo_basic.m`
- `animate_joints.m`
- `move_along_line.m`
- `README.md`
- `report.md` (this file)

## Limitations and potential improvements

- `move_along_line` currently uses unconstrained numerical optimization (no joint limits). Adding joint limits and using a constrained optimizer (lsqnonlin / fmincon) or a Jacobian with damping would be more robust.
- Add unit tests for FK (sample configurations with known end-effector positions).
- Provide an analytical IK solver for 2- and 3-link robots (closed-form) for reliability and speed.
- Export sample PNG frames for documentation (could be automated by running scripts and saving figures).

## Verification

- Example images used in this report are included in the `frames/` subfolder. These images demonstrate the demo, an animation frame, and a move-along-line example.
- The plotting and demo scripts have been exercised to produce the example PNGs and the animated GIF included in `frames/`.

## Example images

Below are example images created for the demo and included with this submission. Files are in the `frames/` subfolder.

Basic demo image:

<img src="frames/basic_demo.png" alt="Basic demo" style="width:60%; display:block; margin: 10px auto;" />

Animation sample frame:

<img src="frames/anim_frame_020.png" alt="Animation sample" style="width:60%; display:block; margin: 10px auto;" />

Move-along-line sample frame:

<img src="frames/line_frame_020.png" alt="Line sample" style="width:60%; display:block; margin: 10px auto;" />

Animated GIF (animation):

<img src="frames/animation.gif" alt="Animation GIF" style="width:60%; display:block; margin: 10px auto;" />

## Questions answered

This report documents the implementation and demonstrates answers to the assignment questions below. Each item lists the implemented artifact and a representative image present in the `frames/` folder.

- Basic: create a function to return a 3x3 homogeneous transform for translation (a,b) and rotation w.
  - Implemented in: `transform2d.m`.
  - Demonstration: shown in the robot diagrams below (frame origins and local axes use the transforms).

- Basic: plot 2D frames.
  - Implemented in: `plotFrame.m` and used throughout the demos.
  - Demonstration image:

  <div style="text-align:center">
  <img src="frames/basic_demo.png" alt="Basic demo" style="width:60%; display:block; margin: 10px auto;" />
  <p><em>Figure: Basic robot diagram showing local frames and link geometry (see `basic_demo.png`).</em></p>
  </div>

- Basic: plot a 2D robot with at least three links.
  - Implemented in: `plotRobotNLinks.m` and `demo_basic.m`.
  - Demonstration: included in `basic_demo.png` above and in the animation frames.

- Advanced: animate robot by moving joints.
  - Implemented in: `animate_joints.m`.
  - Representative animation frame:

  <div style="text-align:center">
  <img src="frames/anim_frame_020.png" alt="Animation sample" style="width:60%; display:block; margin: 10px auto;" />
  <p><em>Figure: Animation sample frame from the joint-space animation (`anim_frame_020.png`).</em></p>
  </div>

- Advanced: generalize the robot plotting to N links.
  - Implemented in: `plotRobotNLinks.m` (supports arbitrary link counts via input arrays of link lengths and joint angles).

- Advanced: move the robot end-effector along a straight line.
  - Implemented in: `move_along_line.m` (numerical IK per target point using unconstrained optimization).
  - Representative frame:

  <div style="text-align:center">
  <img src="frames/line_frame_020.png" alt="Line sample" style="width:60%; display:block; margin: 10px auto;" />
  <p><em>Figure: Move-along-line sample (`line_frame_020.png`) showing the end-effector following a straight target path.</em></p>
  </div>

All images referenced above are located in the `frames/` subfolder and are embedded in this document.


