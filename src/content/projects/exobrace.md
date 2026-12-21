---
title: "Knee Exoskeleton (ExoBrace)"
date: 2026-12-21
description: "Designed a powered rigid knee exoskeleton to help people with limited knee strength walk. Sized the actuator for 40.4 N·m and 60 rpm at the knee, and developed a phase-scheduled impedance controller with range-of-motion limits."
tags:
  - Product Design and Development Process
  - Biomechanics
  - Control Systems
  - Actuator Selection
  - Mechanical Design
  - SolidWorks
  - Medical Device Design Controls

cover:
  image: "/images/exobrace/exobrace_cad.jpg"
  alt: "CAD model of the powered knee exoskeleton with the motor and gearbox mounted on the outside of the knee"
  caption: "CAD model of the knee exoskeleton prototype"
---

## Introduction

Our team designed a rigid knee exoskeleton to help people with limited knee strength walk. Mobility disabilities are the most common type of disability in the United States, affecting about 1 in 7 adults (CDC, 2025). The brace supports the knee while the leg carries body weight and lets it swing freely the rest of the time. We took the project from biomechanical analysis through hardware selection, controller design and a CAD model.

**My role:** I designed the controller.

## Setting the Requirements

We first worked out how much torque and speed the brace would need, using published gait data for a walking speed of 1.4 m/s, slightly above the average adult pace.

| Requirement | Value | Basis |
|---|---|---|
| Peak knee torque | 40.4 N·m | 0.48 N·m/kg × 84.1 kg average adult mass (Marsh et al., 2026; Fryar et al., 2025) |
| Peak knee speed | 60 rpm (360°/s) | Healthy walking at 1.4 m/s (Marsh et al., 2026) |
| Peak mechanical power | 111 W | Torque and speed occurring at the same time in the gait cycle |
| Range of motion | 0° to 115° | Covers the 67° used in walking with room to sit (Gale & Anderst, 2020) |
| Runtime | More than 60 min per charge | One supervised walking session |

We modeled the leg as three rigid segments (thigh, shank and foot) moving in the sagittal plane, using segment masses and centers of mass from de Leva (1996).

![Kinematic diagram of the human-exoskeleton system](/images/exobrace/kinematic_diagram.jpg)

Since the brace is a medical device, we also treated it as one. The FDA classifies powered lower-extremity exoskeletons as Class II devices (21 CFR § 890.3480). So we linked each user need to a design input and a way to verify and validate it.

![User needs, design inputs, verification and validation](/images/exobrace/user_needs_table.jpg)

## Selecting the Hardware

| Component | Selection | Why |
|---|---|---|
| Motor | Maxon EC Frameless DT85L | 17.2 N·m peak torque and 1500 rpm nominal speed in a compact frameless package |
| Gearbox | Neugart PLE060, 4:1 planetary | Enough torque with a low ratio that keeps the joint backdrivable; rated for 60 N·m |
| Encoder | Maxon TSX 85 MAG | About 0.035° resolution at the knee after the 4:1 reduction |
| Battery | Nexus 13S1P Molicel P42A | 46.8 V nominal, 196.6 Wh, 0.975 kg |

The gear ratio came from the required torque. With 80% efficiency, the minimum ratio was 40.4 / (17.2 × 0.8) ≈ 2.94. A 1.2 safety factor raised this to 3.52, so we chose 4:1. A higher ratio would add torque but increase friction and reflected inertia, making the brace harder for the wearer to move without power.

With a 1.2 safety factor, the battery needs to supply about 133 W. At 80% depth of discharge, that gives an estimated runtime of about **1.18 hours**, which meets the one-hour requirement.

## Designing the Controller

The brace uses a **phase-scheduled impedance controller** with virtual walls at the range-of-motion limits. Instead of forcing the knee along a fixed path, it makes the joint act like a spring and damper whose stiffness and resting angle change with the phase of the gait cycle.

![Controller block diagram](/images/exobrace/controller_block_diagram.jpg)

- **Phase estimator:** Uses the knee angle and a thigh IMU to classify the wearer as in stance, swing or sitting.
- **Impedance law:** Applies τ = K(θ_eq − θ) − Bω. Stiffness is high in stance to stop the knee from buckling and low in swing so the foot clears the ground.
- **Range-of-motion walls:** Stiff virtual walls at 0° and 115° prevent hyperextension and excessive flexion in every phase, even if the phase is detected wrongly.
- **Torque limiter:** Caps the command at 40.4 N·m before it is converted into a motor current target.

We chose impedance control over position control because the wearer can still produce some knee motion. A position controller would fight them whenever their step timing differed from the reference. The impedance controller only helps as much as needed: assistance stays small when the wearer moves well and grows as the knee deviates.

## Mechanical Design

The motor and gearbox sit on the outside of the knee and drive the calf frame directly through a keyed spindle. A passive hinge on the inside shares the same axis. Two cuffs hold the thigh frame and one holds the calf frame. The battery rides in a waist-mounted cradle, which keeps its weight off the swinging leg.
## Limitations and Next Steps

- **Fixed hinge axis:** The real knee's center of rotation moves as it bends, so a single-axis hinge can shift against the leg (Wang et al., 2021). A moving-axis hinge could follow the knee more closely.
- **Level ground only:** The controller can't recognize stairs or slopes.
- **No fatigue adaptation:** Assistance doesn't change as the wearer tires. A fatigue-aware approach like Zhang et al. (2026) could adjust it during a session.
- **Untested:** The design is conceptual. The next steps are simulating the controller to tune its gains, then bench testing torque, timing and stop response before any user trials.
- **Bulk at the knee:** A shorter gearbox, or a thigh-mounted motor with a belt drive, would give more clearance.

## What We Used

- **CAD:** SolidWorks
- **Motor and gearbox:** Maxon EC Frameless DT85L, Neugart PLE060 4:1
- **Sensing:** Maxon TSX 85 MAG encoder, thigh IMU
- **Power:** Nexus 13S1P Molicel P42A battery
- **Analysis:** Published gait and anthropometric data, rigid-body biomechanical model

## Acknowledgments

Thank you to my teammates, Alexander Rex, Jose Urisar, and Luis Martinez, for their work on the biomechanical analysis, hardware selection and mechanical design. This project came together because of the time and care each of them put into it.
