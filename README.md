# Assignment 1 — 2D Forward Kinematics (RMB600)

This folder contains MATLAB/Octave code for Assignment 1 (2D forward kinematics).

Files:
- `transform2d.m` — returns a 3x3 homogeneous transform for translation (a,b) and rotation w.
- `plotFrame.m` — plots a 2D frame given a 3x3 transform.
- `plotRobotNLinks.m` — plots an N-link planar robot given link lengths and joint angles.
- `fk_pos.m` — forward kinematics returning end-effector [x;y].
- `demo_basic.m` — demo script showcasing a 3-link robot and transform usage.
- `animate_joints.m` — interpolate joint angles and animate the robot.
- `move_along_line.m` — numerically solves inverse kinematics per target along a straight line and animates.

Usage:
1. Open MATLAB or Octave and change directory to this folder.
2. Run `demo_basic` to see a simple 3-link robot plot.
3. Run `animate_joints(linkLengths, q0, q1, steps)` to play an animation.
4. Run `move_along_line(linkLengths, q0, pStart, pEnd, steps)` to move the end-effector along a line.

Notes & assumptions:
- The IK used in `move_along_line` is a simple numerical solver (`fminsearch`) and may find local minima or fail for unreachable targets. Provide sensible start guesses and targets within the robot reach.
- Code is written to be compatible with MATLAB and Octave (with `fminsearch` available).
