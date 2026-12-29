---
title: "Wheeled Bipedal Robot"
description: Design, Simulation, Hardware and PID Balance Control (Completed)
date: 2025-5-4
categories: [Simulation, Robotics, Control]
tags: [robotics, simulation, dynamic, hardware]
author: "Bryan Vas"
image: assets/images/Wheeled_Biped/SIM.png # Feature image for the post
---

# Wheeled Bipedal Robot: Design, Simulation and Hardware

**Status: Completed.** The robot balances on its two wheels on real hardware, using a cascaded PID controller on an ESP32, and is driven with a PS4 controller over an RF serial link. An LQR controller was first developed and tested in simulation (PyBullet).

## The Finished Robot

<div style="margin-bottom: 24px;">
  <div style="position: relative; width: 100%; padding-bottom: 56.25%; height: 0; overflow: hidden;">
    <iframe src="https://www.youtube.com/embed/-MBwY_KK5Sk"
      frameborder="0"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
      allowfullscreen
      style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
    </iframe>
  </div>
  <div style="text-align: center; margin-top: 8px; font-weight: bold;">PID balance control on the hardware, driven with a PS4 controller (<a href="https://www.youtube.com/watch?v=-MBwY_KK5Sk">watch on YouTube</a>)</div>
</div>

<div style="margin-bottom: 24px;">
  <div style="position: relative; width: 100%; padding-bottom: 56.25%; height: 0; overflow: hidden;">
    <iframe src="https://www.youtube.com/embed/uOHhxvVb0Jg"
      frameborder="0"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
      allowfullscreen
      style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
    </iframe>
  </div>
  <div style="text-align: center; margin-top: 8px; font-weight: bold;">Balancing and driving on the road (<a href="https://youtu.be/uOHhxvVb0Jg">watch on YouTube</a>)</div>
</div>

<div style="display: flex; justify-content: center; margin-bottom: 24px;">
  <div style="max-width: 420px; width: 100%;">
    <img src="assets/images/Wheeled_Biped/biped_final.jpeg" alt="The finished wheeled bipedal robot" style="width: 100%; height: auto; border-radius: 8px;">
    <div style="text-align: center; margin-top: 8px; font-weight: bold;">The finished robot</div>
  </div>
</div>

## Hardware Controller (PID)

The firmware (`BIPED_ISM`) runs on an ESP32 under FreeRTOS, split into three loops:
- **IMU loop, ~3 kHz:** ISM330DHCX IMU over SPI, with gyro bias calibration and exponential filtering. The newest sample is handed to the controller through a one-slot FreeRTOS queue.
- **Balance control task, ~1 kHz:** a cascaded PID controller.
- **Leg task, ~100 Hz:** inverse kinematics of the legs.

**Balance control**
- An outer **velocity PID** turns the commanded speed into a target pitch angle (limited to ±3°).
- An inner **pitch PID** (derivative taken from the gyro rate, clamped integral) outputs a wheel acceleration. This is integrated into wheel speed for the two stepper motors (MKS TMC2160-OC drivers, 12,800 microsteps per revolution).
- **Gain scheduling:** the pitch gains are reduced linearly as the robot lowers its body, since a shorter robot needs softer control.
- **Turning:** a filtered differential wheel-speed feed-forward from the commanded turn rate.

**Legs**
- Two servos per leg, driven through a PCA9685 PWM driver.
- Closed-form inverse kinematics of the leg linkage sets the body height (200–330 mm) and the body roll (by shortening one leg).
- A fitted, height-dependent fore/aft offset keeps the wheels under the centre of mass at every height.

## Wireless Control

- Driven with a **PS4 (DualShock 4) controller**. Commands are sent over an **HC-12 RF serial link** as simple text lines.
- The controller sets speed, turn rate, body height, roll and pitch, and arms or disarms the robot (hold for 1 s; while disarmed, all commands fade to zero).
- **Live PID tuning from the controller:** the gains can be nudged with buttons while the robot balances, and the current gains are sent back over the same radio link at about 50 Hz.

## Simulation in PyBullet (LQR)

Before the hardware, a Linear Quadratic Regulator (LQR) was implemented for the robot in simulation. As an optimal state-feedback controller, LQR uses a model of the system and offers improved performance over traditional PID controllers.

<!-- Full-width video with label -->
<div style="margin-bottom: 24px;">
  <div style="position: relative; width: 100%; padding-bottom: 56.25%; height: 0; overflow: hidden;">
    <iframe src="https://youtube.com/embed/cU9GdywgIZA"
      frameborder="0"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
      allowfullscreen
      style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
    </iframe>
  </div>
  <div style="text-align: center; margin-top: 8px; font-weight: bold;">Basic Implementation (without white noise)</div>
</div>

<!-- Two half-width videos side by side with labels -->
<div style="display: flex; gap: 16px;">
  <div style="flex: 1;">
    <div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden;">
      <iframe src="https://youtube.com/embed/abBMGKY4s2A"
        frameborder="0"
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
        allowfullscreen
        style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
      </iframe>
    </div>
    <div style="text-align: center; margin-top: 8px; font-weight: bold;">(with Filtered Gaussian Noise std:0.2)</div>
  </div>
  <div style="flex: 1;">
    <div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden;">
      <iframe src="https://youtube.com/embed/0Fu-uNR4_DY"
        frameborder="0"
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
        allowfullscreen
        style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
      </iframe>
    </div>
    <div style="text-align: center; margin-top: 8px; font-weight: bold;">Plots, of various filters implemented</div>
  </div>
</div>

### Overview

- The 3 videos shown above display the implementations of LQR, in both perfect world, and real world scenarios.
- Real world scenario is achieved by adding gaussian noise to all sensor readings.
- 3 filters have been implemented, namely: low pass (exponential average) filter, moving average filter, and median filter. Here, the LPF + MA filter has been found to give the best results.

## Build and Test Setup

<!-- BEGIN responsive image grid -->
<div style="display: flex; flex-wrap: wrap; justify-content: center; gap: 10px;">
  <div style="flex: 1 1 22%; min-width: 150px;">
    <img src="assets/images/Wheeled_Biped/rando_biped_image.jpeg" alt="Image 1" style="width: 100%; height: auto;">
  </div>
  <div style="flex: 1 1 22%; min-width: 150px;">
    <img src="assets/images/Wheeled_Biped/biped_test_setup.jpeg" alt="Image 2" style="width: 100%; height: auto;">
  </div>
  <div style="flex: 1 1 22%; min-width: 150px;">
    <img src="assets/images/Wheeled_Biped/biped_test_setup_2.jpeg" alt="Image 3" style="width: 100%; height: auto;">
  </div>
  <div style="flex: 1 1 22%; min-width: 150px;">
    <img src="assets/images/Wheeled_Biped/biped_PCB.jpeg" alt="Image 4" style="width: 100%; height: auto;">
  </div>
</div>
<!-- END responsive image grid -->

## Software

- **Programming languages:** Python (simulation), C++ (ESP32 firmware, Arduino + FreeRTOS).

### Source Code

- **Hardware firmware (PID controller):** [BIPED_ISM-master.zip]({{ '/assets/files/BIPED_ISM-master.zip' | relative_url }}). For personal, educational and non-commercial use only; see the LICENSE file inside.
- **Simulation and earlier code:** available on [GitHub](https://github.com/bryanvas-cpu/Ashsish_Biped).

## Acknowledgments

- Design, Software, Hardware, Electronics: me
- Funding: IIT Dhanbad
