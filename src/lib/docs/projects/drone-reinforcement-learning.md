---
title: Visual Vs. Geometric Autonomy Comparison
subtitle: >
  A comparison of visual vs. lidar-based sensing methods to train an obstacle avoiding autonomous drone control model
slug: drone-reinforcement-learning
date: '2026'
updated: '2026-11-30'
tags:
- autonomy
- flight-control
- sensors
- isaac-sim
maturity: prototype
featured: false
visibility: unlisted
order: 10
heroImage: 
---

## Overview
For my Computational Robotics final project at Olin College of Engineering I'm developing and evaluating quadrotor autonomy in NVIDIA Isaac Sim. I'm interested in how the choice of sensor impacts a quadrotor's ability to navigate through a cluttered environment. My earlier swarm project was all about communication between the robots. This project is an extension of that work, looking at how an individual robot uses perception to control its motion.

The MVP is a simulated quadrotor capable of navigating a simple course with static obstacles using a single sensor modality. For the camera based approach I'm proposing to train a reinforcement learning policy that maps camera observations to motor commands. My proposal included ROS 2 for data passing between the various components. I'm thinking of doing the observations and motor commands entirely in Isaac Sim to minimise the amount of integration work I have to do for the initial tests. I'm also contemplating adding a depth head to the model.

My first stretch goal is to compare camera-based and depth-based navigation as I increase obstacle density. I'll be running both approaches on the same courses, same start and goal positions and just see how often each one gets to the goal and how often each one collides with an obstacle. Forest mapping is one application in that scenario as you need the drone to be able to navigate between the trees whilst collecting the imagery. A second stretch goal would be to take the imagery from a simulated flight and use that to reconstruct the scene via 3D Gaussian splatting.

## Milestone 1
My first milestone was to check that my home PC could run Isaac Sim and support RL. I logged in remotely, trained a locomotion policy for the example Ant robot and then ran the trained policy in simulation. The video shows the resulting locomotion.
<video controls playsinline preload="metadata">
  <source src="/images/projects/drone_reinforcement_learning/rl-video-step-0.mp4" type="video/mp4">
</video>

The project repo, baseline obstacle scene and quadrotor model are all ready to upload when I get home. The upload was hampered by a poor connection to my home PC whilst I was out and this in turn limited the amount of remote iteration I could do.

## Milestone 2
For milestone 2 I'll train and test a quadrotor policy to go from waypoint to waypoint in an empty scene with no camera input at all. I'll evaluate it by seeing whether it successfully reaches each waypoint in sequence within the required distance. That will give ne a flight control baseline before I start adding in visual sensing and obstacle avoidance.

### Quadcopter Training Videos

#### November 28, 2026 (16:44:17)

<video controls playsinline preload="none">
  <source src="/images/projects/drone_reinforcement_learning/2026-11-28_16-44-17.mp4" type="video/mp4">
</video>
This was the example behavior from the IsaacSim quadcopter learning project.
#### November 28, 2026 (17:54:34)

<video controls playsinline preload="none">
  <source src="/images/projects/drone_reinforcement_learning/2026-11-28_17-54-34.mp4" type="video/mp4">
</video>
My first step to adoptiong the example project was to alter the drone config to reflect the drone I made over the summer. I accidentally had the thrust ratio set to 1:9 instead of 9:1 in this simulation so the drones crashed repeatedly. This is a pretty funny failure that suprised me after the training run.
#### November 28, 2026 (18:17:06)

<video controls playsinline preload="none">
  <source src="/images/projects/drone_reinforcement_learning/2026-11-28_18-17-06.mp4" type="video/mp4">
</video>

After retuning the drone's properties, I changed the learning environment to have cylinders as trees, and made the size of the environment significantly larger. To help the drone move towards the goal I added a small incremental reward as the agent grew closer to the target. This specific run unfortunately had a really small scene time, so I had to increase it in the next recording.
#### November 28, 2026 (18:38:36)

<video controls playsinline preload="none">
  <source src="/images/projects/drone_reinforcement_learning/2026-11-28_18-38-36.mp4" type="video/mp4">
</video>
Attempting to speed up the drone I removed a penalty correlated with the linear velocity of the agent, and increased the episode time significantly. Unfortunately, the real reason for the slow rate of the drone was the fact that the gradual reward was interpolated across frames, which gave an "optimal" speed to progress towards the target.

#### November 28, 2026 (19:13:46)

<video controls playsinline preload="none">
  <source src="/images/projects/drone_reinforcement_learning/2026-11-28_19-13-46.mp4" type="video/mp4">
</video>
I removed the frame interpolation and the drone became much faster. In this iteration it is still blind (no observations aside from IMU) but the trees are sparse enough to have little impact.
#### November 28, 2026 (19:50:25)

<video controls playsinline preload="none">
  <source src="/images/projects/drone_reinforcement_learning/2026-11-28_19-50-25.mp4" type="video/mp4">
</video>
This test incorperated realistic motor lag and latency. To support real world testing I want to introduce significant signal noise to ensure a robust protocol. You can clearly see the difference with this drones flight path compared to the last "ideal" simulation.
#### November 28, 2026 (20:55:31)

<video controls playsinline preload="none">
  <source src="/images/projects/drone_reinforcement_learning/2026-11-28_20-55-31.mp4" type="video/mp4">
</video>

With the interest of forcing high-velocity navigation, I greatly increased the tree density. The drones in this simulation are still blind to provide a worst-case baseline and crash frequently.
Notably, the tree density is tied to a curriculum state. The trees gradually increase up till halfway through a training run, where they reach a consistent density and let the drone begin working on obstacle avoidance.
#### November 28, 2026 (22:14:12)

<video controls playsinline preload="none">
  <source src="/images/projects/drone_reinforcement_learning/2026-11-28_22-14-12.mp4" type="video/mp4">
</video>

In preperation for introducing LiDAR observation, I removed the angular velocity penalty. I assumed that the drone would be oscillating its heading to "scan" its environment with lidar.
#### November 28, 2026 (22:51:53)

<video controls playsinline preload="none">
  <source src="/images/projects/drone_reinforcement_learning/2026-11-28_22-51-53.mp4" type="video/mp4">
</video>

This was the first simulation with LiDAR. I noticed that it crashed on the first iteration and doesn't orient the lidar towards its front. To fix this I increased the penalty for a crash, and added a small reward to align the X axis with the velocity vector.
#### November 29, 2026 (00:12:10) - Initial view

<video controls playsinline preload="none">
  <source src="/images/projects/drone_reinforcement_learning/2026-11-29_00-12-10-init.mp4" type="video/mp4">
</video>

This is a birds-eye view of the first protocol that visibly performed obstacle avoidance. You can see that the drone "spins" when nearing obstacles and tries to "spin" around a tree. I believe this is to "scan" its environment and get a 360 view.
#### November 29, 2026 (00:12:10) - Perspective view

<video controls playsinline preload="none">
  <source src="/images/projects/drone_reinforcement_learning/2026-11-29_00-12-10-perspective.mp4" type="video/mp4">
</video>

This is a perspective view of the previous protocol.
#### November 29, 2026 (01:17:42)

<video controls playsinline preload="none">
  <source src="/images/projects/drone_reinforcement_learning/2026-11-29_01-17-42.mp4" type="video/mp4">
</video>

I scaled up the observation network to [256, 64, 64] due to the complexity of the lidar data. This had a mild improvement, and I trained for 4x as long.
#### November 29, 2026 (16:24:57)

<video controls playsinline preload="none">
  <source src="/images/projects/drone_reinforcement_learning/2026-11-29_16-24-57.mp4" type="video/mp4">
</video>

This is a recorded after reintroducing the angular velocity penalty. I am looking to see smoother flight, and hope it trains the drone to pick better routes through trees.

#### November 29, 2026 (16:24:57) - LiDAR View
<video controls playsinline preload="none">
  <source src="\images\projects\drone_reinforcement_learning\rl-video-step-0 (1).mp4" type="video/mp4">
</video>
This is a recording with the lidar view as an annotation. Next I will introduce noise + ground pickup for the lidar to mimic real behavior.

Looking at this lidar annotation, I think it would be really helpful to "pitch" the lidar more aggressively on the drone to get better preception when running obstacle avoidance.

*Sidenote: CA Charlie Mawn suggested modeling lidar in a gimbal that kept heading parallel to ground. I think this is a pretty interesting approach and would be interested in modeling this if scope allows*