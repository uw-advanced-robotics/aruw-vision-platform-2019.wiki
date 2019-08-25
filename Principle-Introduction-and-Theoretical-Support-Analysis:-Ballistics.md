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

Most importantly, we must get the rotational transformation of the turret base frame relative to the static frame. Since the robot chassis can get tilted on slopes or from mechanical inconsistencies, the yaw and pitch planes are not always parallel and perpendicular to the world horizontal respectively. So, to get the correct pitch and yaw bearing, the measurements must be converted into the turret base frame first

### Procedure

Relevant lines: 134-167

a. Obtain the static transformation property from chassis center to turret base. This comprises both the translation and quaternion, q1, defining the relative rotation from chassis center to turret base. However, the latter is the default (0, 0, 0, 1) since the turret center is assumed to be mechanically fixed horizontal to the chassis. 

b. Obtain the quaternion, q2, defining the rotation of the chassis relative to the static frame.

c. Invert q1 and q2 for ease of frame transforms. Since `static frame --q2--q1--> base turret frame`, to convert a vector in the static frame to the base turret frame, we apply q1-inverse then q2-inverse to the vector.

## 3. Convert measurements from static frame to turret base frame

### Procedure

Relevant lines: 197-218

a. Obtain the target's position, velocity and acceleration relative to the base turret frame by subtracting our own position, velocities and accelerations from the target's and then multiplying them by q1-inverse then q2-inverse. Note: for production we currently have target acceleration set to 0 due to there being [too much noise for acceleration in our target tracking Kalman Filters](https://github.com/uw-advanced-robotics/aruw-vision-platform-2019/wiki/Principle-Introduction-and-Theoretical-Support-Analysis:-Linear-Kalman-Filters#the-big-problems).

b. Obtain acceleration due to gravity in the turret base frame by multiplying (0, 0, -9.8) by q1-inverse then q2-inverse

## 4. Ballistics calculation

### Rationale

Now that the measurements are in the base turret frame, we derive the ballistics solution.

Let t be time, L be barrel length, V be projectile launch velocity.

Let ![target] be the target position, velocity and acceleration in base turret frame

Let ![pitch] be pitch, ![yaw] be yaw. 0 pitch is horizontal with positive direction going up and 0 yaw is straight ahead with ccw direction being positive.

Let (a, b, c) be acceleration due to gravity in base turret frame

Assume the projectile leaves the barrel at t=0. Equate the path of the target to the path of the projectile:

![large_1]

Rearranging terms (move a, b, c to left and factorize L+Vt):

![large_2] 

Let ![1], ![2], ![3]. Then, summing the squares of the first 2 lines of the simultaneous equations, we get:

![xsqysq]

Because ![obvious]. Similarly, if we add this to the square of the 3rd line of the simultaneous equations, we get:

![xsqysqzsq]

Now we only have an equation of 1 variable, t. Expanding out ![labels] and ![lvt] and then moving all the terms to one side, we get

![final]

A fourth order polynomial that can be solved efficiently.

Once we have solved for t, we can solve for pitch and yaw:

Pitch: ![pitchcalc]

Yaw: divide the second equation by the first equation and we get ![yawcalc]

### Procedure

Relevant lines: 221-258

We use numpy's `roots` function to solve the 4th order polynomial for t and then use the appropriate trigonometry functions to do the final calculation for pitch and yaw.

# Areas for improvement/ Roadmap

a. Performance measurement

b. If required, move this calculation onto the controls side for faster and more consistent response.

c. Further optimizations: if performance measurements determine that the calculation is not fast enough, we could switch to less precise numerical methods such as newton's method to solve for the fourth order polynomial of t

d. Account for variable projectile launch velocities.

e. Simplify calculations if we change to a IMU on turret setup

f. Investigate sources of lag so that we can remove the +0.03 fudge factor

[target]: https://latex.codecogs.com/gif.latex?%28x%2C%20y%2C%20z%29%2C%7E%28v_%7Bx%7D%2C%20v_%7By%7D%2C%20v_%7Bz%7D%29%2C%20%28a_%7Bx%7D%2C%20a_%7By%7D%2C%20a_%7Bz%7D%29
[pitch]: https://latex.codecogs.com/gif.latex?%5Calpha
[yaw]: https://latex.codecogs.com/gif.latex?%5Cbeta
[large_1]: https://latex.codecogs.com/gif.latex?%5Cbegin%7Bpmatrix%7Dx&plus;v_%7Bx%7Dt&plus;%5Cfrac%7B1%7D%7B2%7Da_%7Bx%7Dt%5E%7B2%7D%5C%5Cy&plus;v_%7By%7Dt&plus;%5Cfrac%7B1%7D%7B2%7Da_%7By%7Dt%5E%7B2%7D%5C%5Cz&plus;v_%7Bz%7Dt&plus;%5Cfrac%7B1%7D%7B2%7Da_%7Bz%7Dt%5E%7B2%7D%5Cend%7Bpmatrix%7D%3D%5Cbegin%7Bpmatrix%7DLcos%5Calpha%20cos%5Cbeta%20&plus;%20Vtcos%5Calpha%20cos%5Cbeta%20&plus;%20%5Cfrac%7B1%7D%7B2%7Dat%5E%7B2%7D%5C%5CLcos%5Calpha%20sin%5Cbeta%20&plus;%20Vtcos%5Calpha%20sin%5Cbeta%20&plus;%20%5Cfrac%7B1%7D%7B2%7Dbt%5E%7B2%7D%5C%5CLsin%5Calpha%20&plus;%20Vtsin%5Calpha%20&plus;%20%5Cfrac%7B1%7D%7B2%7Dct%5E%7B2%7D%5Cend%7Bpmatrix%7D
[large_2]: https://latex.codecogs.com/gif.latex?%5Cbegin%7Bpmatrix%7Dx&plus;v_%7Bx%7Dt&plus;%5Cfrac%7B1%7D%7B2%7D%28a_%7Bx%7D-a%29t%5E%7B2%7D%5C%5Cy&plus;v_%7By%7Dt&plus;%5Cfrac%7B1%7D%7B2%7D%28a_%7By%7D-b%29t%5E%7B2%7D%5C%5Cz&plus;v_%7Bz%7Dt&plus;%5Cfrac%7B1%7D%7B2%7D%28a_%7Bz%7D-c%29t%5E%7B2%7D%5Cend%7Bpmatrix%7D%3D%28L&plus;Vt%29%5Cbegin%7Bpmatrix%7Dcos%5Calpha%20cos%5Cbeta%5C%5Ccos%5Calpha%20sin%5Cbeta%5C%5Csin%5Calpha%5Cend%7Bpmatrix%7D
[1]: https://latex.codecogs.com/gif.latex?%5Cb%7B1%7D%20%3D%20x&plus;v_%7Bx%7Dt&plus;%5Cfrac%7B1%7D%7B2%7D%28a_%7Bx%7D-a%29t%5E%7B2%7D
[2]: https://latex.codecogs.com/gif.latex?%5Cb%7B2%7D%20%3D%20y&plus;v_%7By%7Dt&plus;%5Cfrac%7B1%7D%7B2%7D%28a_%7By%7D-b%29t%5E%7B2%7D
[3]: https://latex.codecogs.com/gif.latex?%5Cb%7B3%7D%20%3D%20z&plus;v_%7Bz%7Dt&plus;%5Cfrac%7B1%7D%7B2%7D%28a_%7Bz%7D-c%29t%5E%7B2%7D
[xsqysq]: https://latex.codecogs.com/gif.latex?%28L&plus;Vt%29%5E%7B2%7Dcos%5E%7B2%7D%5Calpha%20%3D%20%5Cb%7B1%7D%5E%7B2%7D%20&plus;%20%5Cb%7B2%7D%5E%7B2%7D
[obvious]: https://latex.codecogs.com/gif.latex?sin%5E%7B2%7D%5Cbeta%20&plus;%20cos%5E%7B2%7D%5Cbeta%20%3D%201
[xsqysqzsq]: https://latex.codecogs.com/gif.latex?%28L&plus;Vt%29%5E%7B2%7D%20%3D%20%5Cb%7B1%7D%5E%7B2%7D%20&plus;%20%5Cb%7B2%7D%5E%7B2%7D%20&plus;%20%5Cb%7B3%7D%5E%7B2%7D
[labels]: https://latex.codecogs.com/gif.latex?%5Cb%7B1%7D%5E%7B2%7D&plus;%5Cb%7B2%7D%5E%7B2%7D&plus;%5Cb%7B3%7D%5E%7B2%7D
[lvt]: https://latex.codecogs.com/gif.latex?%28L&plus;Vt%29%5E%7B2%7D
[final]: https://latex.codecogs.com/gif.latex?%5B%5Cfrac%7Bax%5E%7B2%7D%20&plus;%20ay%5E%7B2%7D%20&plus;%20az%5E%7B2%7D%7D%7B4%7D%5Dt%5E%7B4%7D%20&plus;%20%5Bv_%7Bx%7Da_%7Bx%7D&plus;v_%7By%7Da_%7By%7D&plus;v_%7Bz%7Da_%7Bz%7D%5Dt%5E%7B3%7D%20&plus;%20%5Bv_%7Bx%7D%5E%7B2%7D&plus;v_%7By%7D%5E%7B2%7D&plus;v_%7Bz%7D%5E%7B2%7D&plus;a_%7Bx%7Dx%20&plus;a_%7By%7Dy&plus;a_%7Bz%7Dz-V%5E%7B2%7D%5Dt%5E%7B2%7D%20&plus;%20%5B2%28xv_%7Bx%7D&plus;yv_%7By%7D&plus;zv_%7Bz%7D-VL%29%5Dt%20&plus;%20%5Bx%5E%7B2%7D%20&plus;%20y%5E%7B2%7D%20&plus;%20z%5E%7B2%7D-L%5E%7B2%7D%5D%20%3D%200
[pitchcalc]: https://latex.codecogs.com/gif.latex?sin%5Calpha%20%3D%20%5Cfrac%7B%5Cb%7B3%7D%7D%7BL&plus;Vt%7D
[yawcalc]: https://latex.codecogs.com/gif.latex?tan%20%5Cbeta%20%3D%20%5Cfrac%7B%5Cb%7B2%7D%7D%7B%5Cb%7B1%7D%7D