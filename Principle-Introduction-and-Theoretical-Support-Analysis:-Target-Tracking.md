# Introduction

This page presents the algorithm we use for persistent target tracking. Our system is able to identify and ID plates across time. Having distinguished the available targets from one another, it then designates a primary target that it tries to aim and fire at consistently. The entire decision process for the algorithm is shown in the flowchart below.

# Relevant Files
- `aruw_vision/src/tracked_target.py`
- `aruw_vision/src/target_tracker.py`
- `aruw_vision/src/aim_turret.py`

# Flowchart

![flowchart](https://i.imgur.com/kH1Eb1e.png)

# Areas for improvement/ Roadmap

- Clustering algorithm so that we can determine which plates belong to the same robot
- Experiment with using a tracker to improve target correlation instead of relying on detections + distance to predictions alone