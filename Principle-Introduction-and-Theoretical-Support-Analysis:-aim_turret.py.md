# Introduction

This page introduces the theory behind the ballistics calculation for determining pitch and yaw used in aim_turret.py. See function `calc_pitch_yaw` starting at line 186.

# Theory summary

Our robot conditions and assumptions:
- Single IMU on chassis
- Odometry data (linear and angular position, twist and acceleration) of our own robot is being tracked in the static frame ('odom' frame)
- Linear position, velocity and acceleration of the primary target to be aimed at is being tracked in the static frame ('odom' frame)
- Friction and air resistance are negligible
- turret base frame (named "base_turret_home") is the frame of reference from the intersection between the pitch and yaw axes on the robot's turret
- acceleration due to gravity is a constant -9.8 in the z-direction
- projectile launch velocity is always constant every shot (defined by `self.BULLET_V`)
- Using ROS coordinates: +x is straight ahead, +y is left, +z is up

The algorithm first converts the measurements in the static frame into measurements in the turret base frame and then solves for pitch and yaw by solving the parametric equation for time of projectile flight.

# Detailed breakdown

## 1. Predict states at current time

### Rationale

Since the measurements are not continuous, they were obtained some time in the past. Since our ballistics calculation assumes that the projectile is being launched at time now, we use our constant acceleration model for odometry and target tracking to forecast ahead to predict their state at the current time. (The +0.03 on line 128 is a fudge factor added in to mitigate other sources of lag, have not investigated, is an area for further improvement).  

### Procedure

Relevant lines: 128-139

Use the `get_predicted_primary_target_state` function (line 128) and `_predict_const2deriv_state` function (line 138)

## 2. Obtain position and transformation property of turret base frame in the static frame

### Rationale

Our odometry measurements are of the chassis center (named "base_center") and not of the turret base frame. To get measurements in the turret base frame, we must first locate turret base frame in the static frame.

Most importantly, we must get the rotational transformation of the turret base frame relative to the static frame. Since the robot chassis can get tilted on slopes or from mechanical inconsistencies, the yaw and pitch planes are not always parallel and perpendicular to the world horizontal respectively. See image below for an example:

So, to get the correct pitch and yaw bearing, the measurements must be converted into the turret base frame first

### Procedure

Relevant lines: 134-167

a. Obtain the static transformation property from chassis center to turret base. This comprises both the translation and quaternion, q1, defining the relative rotation from chassis center to turret base. However, the latter is the default (0, 0, 0, 1) since the turret center is assumed to be mechanically fixed horizontal to the chassis. 

b. Obtain the quaternion, q2, defining the rotation of the chassis relative to the static frame.

c. Invert q1 and q2 for ease of frame transforms. Since `static frame --q2--q1--> base turret frame`, to convert a vector in the static frame to the base turret frame, we apply q1-inverse then q2-inverse to the vector.

## 3. Convert measurements from static frame to turret base frame

### Procedure

Relevant lines: 197-218

a. Obtain the target's relative translations by subtracting our own position and velocities from the target's and then multiplying them by q1-inverse then q2-inverse

b. Do the same for gravity acceleration by multiplying (0, 0, -9.8) by q1-inverse then q2-inverse

## 4. Ballistics calculation

### Rationale

Now that the measurements are in the base turret frame, we derive the ballistics solution.

### Procedure

Relevant lines: 221-258

Let t be time, L be barrel length, V be projectile launch velocity.

Let ![vtarget] be the target position, velocity and acceleration in base turret frame

Let ![pitch] be pitch, ![yaw] be yaw. 0 pitch is horizontal with positive direction going up and 0 yaw is straight ahead with ccw direction being positive.

Let (a, b, c) be the acceleration due to gravity in base turret frame

Assume the projectile leaves the barrel at t=0. Equate the path of the projectile to the path of the target:

![large_1]

[vtarget]: http://chart.apis.google.com/chart?cht=tx&chl=(x,y,z),(v_{x},v_{y},v_{z}),(a_{x},a_{y},a_{z})
[pitch]: http://chart.apis.google.com/chart?cht=tx&chl=\alpha
[yaw]: http://chart.apis.google.com/chart?cht=tx&chl=\beta
[large_1]: http://chart.apis.google.com/chart?cht=tx&chl=\begin{pmatrix}x\\%2Bv_{x}t+\frac{1}{2}a_{x}t^{2}\\\0\\\0\end{pmatrix}=\begin{pmatrix}0\\\0\\\0\end{pmatrix}