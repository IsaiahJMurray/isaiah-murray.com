---
title: Visual Vs. Geometric Autonomy Comparison
subtitle: >
  A simulated quadrotor navigation study comparing a grayscale camera and a multizone time-of-flight depth sensor
slug: drone-reinforcement-learning
date: '2026'
updated: '2026-12-13'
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
For my Computational Robotics final project at Olin College of Engineering I trained a simulated quadrotor to fly through a forest of cylindrical obstacles in NVIDIA Isaac Sim. The aim was to see how the choice of sensor affects whether or not the drone gets to its goal. My earlier project had been one on swarm communication. This one was about perception and how a single robot uses that to control its own motion.

On 384 identical courses (trees as white cylinders on a gray ground) the grayscale camera achieved an average of 66.8% goal reach and the time of flight depth sensor 69.7%. The policy with no obstacle observations achieved 0/384.

### System Diagram
This milestone sketch shows the early depth sensor prototype along with the planned RGB camera variant. The final camera policy was grayscale. The lower panel shows how the depth policy combines range data, vehicle state and waypoint data to produce the flight control commands.
<img src="/images/projects/drone_reinforcement_learning/IMG_4343.jpg" alt="System Diagram"/>


## Final sensor comparison

Both policies used PPO in Isaac Lab (Chosen due to its compatibility with NVIDIA graphics drivers & accurate lighting simulation) to navigate toward a waypoint in a forest of cylindrical obstacles. Both received the same 12 state and goal values and ran at 50 Hz, commanding collective thrust and roll, pitch, and yaw moments. The camera supplied 48 x 48 grayscale frames at 50 Hz. The multizone time-of-flight (ToF) depth sensor modeled the ST VL53L5CX, with an 8 x 8 range grid at 15 Hz.

![48 x 48 grayscale camera observation](/images/projects/drone_reinforcement_learning/camera-observation.png)
![8 x 8 time-of-flight range grid](/images/projects/drone_reinforcement_learning/tof-observation.png)

### Original benchmark

I trained two policies for each sensor from separate seeds in easy simulated conditions (a plain scene policy for the camera and a shade policy for ToF). Each of these used 256 parallel environments and 4,000 PPO rollout iterations.

| Policy | Training seed 42 | Training seed 1 | Mean goal reach rate |
| --- | ---: | ---: | ---: |
| Camera, 48 x 48 | 68.1% (507/744) | 63.6% (360/566) | 65.9% |
| ToF, 8 x 8 | 57.6% (304/528) | 71.9% (332/462) | 64.7% |
| No obstacle sensor | 0 of 128 | | 0.0% |

### Follow-up on 384 identical new courses

I re-ran the frozen checkpoints on the same 384 previously unseen forest layouts and start/goal pairs. Each course had 500 trunks and each checkpoint got one full episode per course. Success was defined as getting within 0.5m of the waypoint (at less than 1.0m/s) prior to a collision, a height violation or a 25 second timeout.

| Policy | Training seed 42 | Training seed 1 | Mean goal reach rate |
| --- | ---: | ---: | ---: |
| Camera, 48 x 48 | 67.4% (259/384) | 66.1% (254/384) | 66.8% |
| ToF, 8 x 8 | 64.6% (248/384) | 74.7% (287/384) | 69.7% |
| No obstacle sensor | 0 of 384 | | 0.0% |

The depth sensor had a mean that was 2.9pp higher and its two training runs were 10.2 points apart. Which sensor came out on top depended on which checkpoints you looked at. This follow-up used different courses and a different episode counting methodology to the original benchmark.

## Camera development by checkpoint

I started off with a 48x48 camera trained on the plain scene, then trained another 48x48 policy with textures and camera effects. The final run took the input resolution up to 96x96. Each row uses the same checkpoint in both tests. The camera effects were noise, exposure error, vignetting and motion blur.

| Camera checkpoint | Plain test | Textured test with camera effects | What changed |
| --- | ---: | ---: | --- |
| 48 x 48, trained plain | 68.1% (507/744) | 7.2% (85/1188) | The original policy struggled when the scene appearance changed. |
| 48 x 48, trained textured | 13.6% (112/822) | 29.6% (206/697) | Training for the textured scene recovered 22.4 percentage points in that test. |
| 96 x 96, trained textured | 1.1% (10/935) | 38.5% (175/454) | This run gained about 9 points in the textured test and transferred worse to the plain scene. |

These are exploratory results from one training run per row. The plain trained checkpoint used 4k iterations and each of the textured trained check points used 2k.

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 280px), 1fr)); gap: 1rem;">
  <figure style="margin: 0; min-width: 0;">
    <figcaption><strong>48 x 48, plain-trained</strong></figcaption>
    <video controls playsinline preload="none" aria-label="Plain-trained camera policy replay in the textured forest" style="width: 100%;">
      <source src="/images/projects/drone_reinforcement_learning/camera-plain-trained-textured-test.mp4" type="video/mp4">
    </video>
  </figure>
  <figure style="margin: 0; min-width: 0;">
    <figcaption><strong>48 x 48, textured-trained</strong></figcaption>
    <video controls playsinline preload="none" aria-label="Textured-trained camera policy replay in the textured forest" style="width: 100%;">
      <source src="/images/projects/drone_reinforcement_learning/camera-textured-trained-textured-test.mp4" type="video/mp4">
    </video>
  </figure>
</div>

Both clips are of the textured test at the same camera resolution and show individual runs. The table contains the full evaluation.

### Same flight at two camera resolutions

<video controls playsinline preload="none" poster="/images/projects/drone_reinforcement_learning/camera_48_vs_96_poster.jpg" aria-label="Simulated forest replay comparing 48 x 48 and 96 x 96 camera inputs at the same poses">
  <source src="/images/projects/drone_reinforcement_learning/camera_48_vs_96.mp4" type="video/mp4">
</video>

The left panel shows the reference scene. The center and right panels show the two grayscale inputs at the same poses, with camera effects enabled.

## ToF under brighter lighting

The shade trained 8x8 ToF policy got to 57.6% in shade and 18.4% (139/757) at a simulated 5,000 lux, with the modeled range in that condition dropping to around 0.8 m. A separate checkpoint trained at 5,000 lux got 0 of 151 in that same lighting. The shade trained checkpoint used 4k iterations and the bright trained checkpoint used 2k. The ToF lighting test and the camera texture and effects test both looked at different parts of the simulation.

<video controls playsinline preload="none" poster="/images/projects/drone_reinforcement_learning/tof_shade_vs_daylight_poster.jpg" aria-label="Simulated ToF range grid in shade and at 5,000 lux">
  <source src="/images/projects/drone_reinforcement_learning/tof_shade_vs_daylight.mp4" type="video/mp4">
</video>

In the poster frame, the shade model returns ranges in 32 of 64 zones and the 5,000-lux model returns none. Dark cells indicate no return.

### What I learned

In the plain simulated forest we got similar goal reach rates with the low-res camera and the multizone depth sensor across the matched courses. Both policies of course performed poorly when the conditions changed. This was a simulation only comparison with two training runs per sensor in the main benchmark. The sensor rates and heading rewards were quite different between the camera and ToF.

## Milestone 1
My first milestone was to check that my home PC could run Isaac Sim and support RL. I logged in remotely, trained a locomotion policy for the example Ant robot and then ran the trained policy in simulation. The video shows the resulting locomotion.
<video controls playsinline preload="metadata">
  <source src="/images/projects/drone_reinforcement_learning/rl-video-step-0.mp4" type="video/mp4">
</video>



## Milestone 2
Since Milestone 1 I've taken the Isaac Lab quadcopter example and turned it into a waypoint navigation task with cylindrical obstacles. The baseline policy (no obstacle observations) was quite collision prone in dense layouts. With the addition of simulated LiDAR we saw the quadrotor steering around individual obstacles, though there were some runs where it did exhibit quite a bit of yawing up against trees. Those videos are evidence of early obstacle avoidance.

### Quadcopter Training Videos; LiDAR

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
  <source src="/images/projects/drone_reinforcement_learning/rl-video-step-0%20%281%29.mp4" type="video/mp4">
</video>
This is a recording with the lidar view as an annotation. Next I will introduce noise + ground pickup for the lidar to mimic real behavior.

Looking at this lidar annotation, I think it would be really helpful to "pitch" the lidar more aggressively on the drone to get better preception when running obstacle avoidance.

*Sidenote: CA Charlie Mawn suggested modeling lidar in a gimbal that kept heading parallel to ground. I think this is a pretty interesting approach and would be interested in modeling this if scope allows*
