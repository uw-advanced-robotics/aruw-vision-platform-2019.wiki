# Introduction

This page introduces the theory behind the ballistics calculation for determining pitch and yaw used in aim_turret.py. See function `calc_pitch_yaw` starting at line 186.

# Theory summary

Our robot conditions and assumptions:
- Single IMU on chassis
- Odometry data (linear and angular position, twist and acceleration) of our own robot is being tracked in the static frame ('odom' frame)
- Linear position, velocity and acceleration of the primary target to be aimed at is being tracked in the static frame ('odom' frame)
- Friction and air resistance are negligible
- turret base frame is the frame of reference from the intersection between the pitch and yaw axes on the robot's turret

The algorithm first converts the measurements in the static frame into measurements in the turret base frame and then solves for pitch and yaw by solving the parametric equation for time of projectile flight.

# Detailed breakdown

## 1. Conversion from static frame to turret base frame

### Rationale

Since the robot chassis can get tilted on slopes or from mechanical inconsistencies, the yaw and pitch planes are not always parallel and perpendicular to the horizontal respectively. See image below for an example:

To get the correct pitch and yaw bearing, the measurements must be converted into the turret base frame first

### Procedure

Relevant lines: 197-218

