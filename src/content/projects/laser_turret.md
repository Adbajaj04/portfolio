---
title: "IoT Laser Turret"
date: 2026-12-21
description: "Built an autonomous, WiFi-controlled laser turret with a two-person team, from breadboard to custom PCB over four iterations. It hit 8 targets and tied for 4th place out of 16 teams, competing against teams of four and five."
tags:
  - Mechatronics
  - Internet of Things
  - Embedded Systems
  - ESP32
  - MicroPython
  - MQTT
  - PCB Design
  - KiCad
  - Stepper Motor Control
  - 3D Printing
  - Automation
  - Robotics

cover:
  image: "/images/laser-turret/final_turret.jpg"
  alt: "The finished laser turret: a 3D-printed pan-tilt head with two stepper motors and a laser, next to the custom purple PCB on a printed base that houses the battery"
  caption: "The final iteration of our laser turret"
---

## Introduction

The final project for ENME441 at the University of Maryland was a competition: build an autonomous laser turret that finds and hits targets on its own. Every team's turret sat on the edge of a shared circular field, along with globes hung at different heights. On competition day, the course published every target's position online. Each turret had to download those positions, work out where to aim, and hit as many targets as it could, with no one touching it once the match started.

There were two of us. Most teams had four or five people. We built everything ourselves: the electronics, a custom PCB, 3D-printed parts, the embedded code and a web dashboard. We went through four hardware iterations in the process. On competition day the turret **hit 8 targets** and we **tied for 4th place out of 16 teams**.

**Team:** Me and Diane Enyi, a team of two.

## The Challenge

| Requirement | Detail |
|---|---|
| Controller | ESP32-C3 running MicroPython |
| Motion | Two 28BYJ-48 stepper motors (azimuth and altitude) driven through one shift register |
| Control | Browser-based interface over WiFi, no cables to the turret |
| Power | Fully wireless, from an on-board battery pack |
| Targeting | Fully automated from a `positions.json` file published on the day |
| Firing | Laser pulsed at 10 Hz for 5 s on each target, and off at all other times |
| Field | Turrets 1.68 m from the center, globes up to 1.93 m high |

The turret had to know where everything was without seeing it. All it got was a list of coordinates. Everything else came down to geometry, calibration and motors that go exactly where they're told.

## The Electronics

![The custom PCB mid-assembly in a helping-hands clamp, with IC sockets and header pins soldered in](/images/laser-turret/pcb_soldering.jpg)
*Hand-soldering the custom PCB: IC sockets for the shift register and motor driver, plus headers for the ESP32 and motors*

| Component | Part | Role |
|---|---|---|
| Microcontroller | ESP32-C3 SuperMini | Runs everything: WiFi, MQTT, motion, targeting |
| Shift register | 74HC595 | Turns 3 GPIO pins into 8 motor outputs |
| Motor driver | ULN2803 Darlington array | Supplies the coil current the shift register can't |
| Motors | 2 × 28BYJ-48 steppers | Azimuth (base rotation) and altitude (laser tilt) |
| Laser driver | 2N7000 MOSFET with gate pulldown | Lets a 3.3 V pin switch the 5 V laser, and keeps it off at boot |
| Power | USB battery pack | Fully wireless operation |

We designed a **custom two-layer PCB in KiCad**, from schematic capture through routing, ground pours, ERC/DRC checks and Gerber files for fabrication. Then we hand-soldered it, using IC sockets so the chips could be swapped out during debugging, and keyed connectors for the motors and laser so nothing could be plugged in backwards. Both motors share a single shift register, so the ESP32 drives the whole turret with just three pins for the motors and one for the laser.

## From Breadboard to Finished Product

The turret went through **four iterations**, and each one taught us something the previous one couldn't.

1. **Breadboard prototype.** We wired the full circuit on a breadboard first and mounted the motors on our 3D-printed pan-tilt head, to prove that every part worked and to develop the code against known-good hardware.
2. **Custom PCB.** The KiCad board replaced the jumper-wire tangle with something compact and solid.
3. **Integrated turret.** The PCB, motors, laser and battery pack came together on the turret itself, and the system ran on its own power for the first time.
4. **Final build.** We refined the mechanics, wiring and mounting into the competition-ready version.

![The full circuit on a breadboard with dozens of jumper wires, wired to the 3D-printed pan-tilt head](/images/laser-turret/breadboard.jpg)
*Iteration 1: the full circuit on a breadboard, driving the 3D-printed pan-tilt head*

![The custom PCB mounted on a 3D-printed base that holds the battery pack, wired to the pan-tilt head](/images/laser-turret/iteration_3.jpg)
*Iteration 3: the PCB, battery pack and pan-tilt head together on one 3D-printed base*

Debugging hardware taught us a lot along the way. When something failed, we wrote a standalone test script that bypassed all the project code, so we could tell immediately whether a problem was hardware or software. That's how we found that a laser stuck permanently on was a MOSFET placed backwards: current was flowing through its internal body diode, so the gate had no control at all.

## The Mechanical Design

We designed and **3D-printed** every structural part of the turret:

- **Pan-tilt head:** The azimuth motor sits in a printed housing and turns a yoke that carries the altitude motor. The altitude motor tilts a printed holder that grips the laser module.
- **Base and enclosure:** A single printed base holds the pan-tilt head and doubles as a case for the USB battery pack, with the custom PCB mounted on top. The whole turret is one self-contained, wireless unit.
- **Field requirements:** The base marks the exact center of rotation so the turret can be placed precisely over its assigned position, and the tilt mount has enough range to reach globes hanging high above the floor.

## The Software

The turret runs **MicroPython** on the ESP32. The code is split into modules, each with one job:

| Module | What it does |
|---|---|
| `geometry.py` | Converts field coordinates into azimuth and altitude angles |
| `targets.py` | Downloads `positions.json` and builds the sorted target list |
| `motion.py` | Coordinated two-axis moves with backlash compensation |
| `laser.py` | Laser on/off and 10 Hz pulsed firing |
| `targeting.py` | Load, aim, align and the automated firing sequence |
| `comms.py` | MQTT commands in, telemetry out |
| `turret.py` | Wires everything together and starts it at boot |

### IoT: talking to the turret

The turret is an **IoT device**. It connects over WiFi to a cloud **MQTT broker (HiveMQ)** and subscribes to a command topic. It publishes its live state (angles, laser status, current target, mode) every two seconds. Because the ESP32 makes only outbound connections, it works even on the campus IoT network, which blocks all inbound traffic. A broker "last will" message flags the turret as offline the moment it loses its connection.

### Aiming

Each target position comes in polar form (distance from center and angle). The turret converts its own position and each target's into x–y coordinates. From those it works out the azimuth relative to the field center, which is the turret's zero, and the altitude from the height difference and floor distance. The targets are then sorted by azimuth, so the base sweeps in one direction instead of swinging back and forth.

### Motion control

A hardware timer steps both motors in the background. A DDA-style algorithm spreads each axis's steps evenly, so both axes **start and finish every move at the same moment**. Everything else runs cooperatively on **asyncio**, so the turret keeps listening for commands, including an emergency stop, while the motors move and the laser fires.

### Automation

One command runs the whole match. The turret downloads the positions, computes the angles for all 18 targets, and then for each one moves there, waits until it arrives, and pulses the laser at 10 Hz for exactly 5 seconds. A `finally` block guarantees the laser turns off however a sequence ends, whether it finishes, is stopped or fails.

## The Dashboard

![The web dashboard, with a STOP button, angle and jog controls, laser controls, zeroing and competition targeting](/images/laser-turret/dashboard.jpg)
*An early version of the web dashboard*

We built a browser **dashboard in HTML and JavaScript**, developed with the help of AI, that talks to the turret over the same MQTT broker using WebSockets. It shows live telemetry and has controls for everything:

- Go-to-angle, jog and fine-step controls, down to a single motor half-step (0.088°)
- Laser on/off and timed firing
- Zeroing, plus a full target table with **Aim** and **Align** buttons for calibration
- A one-click button that runs the full automated sequence
- A STOP button, also mapped to the spacebar

Using AI as a development partner let a two-person team build a dashboard of this scope in the time we had. We still had to understand, test and debug every piece of it.

## Testing and Calibration

We tested at every level, from single components to full system runs.

- **Hardware tests:** a standalone script to spin each motor and blink the laser, separating hardware faults from software ones
- **Command tests:** every MQTT command and every malformed one, sent through MQTT Explorer
- **Repeatability tests:** zero, move away, return, and measure the error

Repeatability testing turned up our toughest problem: the zero wouldn't stay put. The cause was **gear backlash**, 1 to 2 degrees of slack in the stepper gearboxes. We fixed it in software: every absolute move now finishes travelling in the same direction, overshooting slightly and coming back if needed, so the slack is always taken up the same way. We also lowered the step rate from 833 to 400 steps per second for more torque and no skipped steps.

Calibration on the day took a single click. After aiming at one trusted target and fine-tuning onto it, the **Align** command reset the turret's reference, and every other target shifted with it.

## Competition Day

Competition day was electric. Sixteen turrets lined the edge of the field, every team running last-minute checks, lasers flickering across the room during calibration and nobody quite sure whose turret would hold up.

Setup was the one window when we could touch the turret. We centered it over our marked position, pointed it at the field center, leveled the laser and zeroed it. Then came calibration, with no hands allowed, only commands from the dashboard: load the targets, aim, fine-step, align.

Then we hit **Run**.

Our turret swept around the field, stopping at each target and pulsing for five seconds before moving on. **We hit 8 targets** and **tied for 4th place out of 16 teams**. Across the field, many teams struggled to land hits at all, held back by faulty hardware or software, and nearly every team had twice as many people as we did. Watching a turret we'd built from a bare breadboard finish the sequence on its own was the best moment of the semester.

## What I Learned

This project was one of the best learning experiences I've had, because it pulled together nearly everything in **mechatronics, automation and robotics**:

- **Embedded systems:** writing real-time MicroPython where timing matters, with hardware timers, interrupts and cooperative multitasking
- **IoT:** cloud-brokered MQTT messaging, telemetry and remote control of a physical device
- **Electronics:** shift registers, Darlington drivers, MOSFET switching, decoupling, and designing and soldering a custom PCB
- **Motion control:** coordinated multi-axis stepper control, and dealing with real mechanical imperfections like backlash
- **Systems engineering:** iterating from a prototype to a finished product, testing every layer, and debugging across hardware, firmware and software
- **Working as a small team:** two people covering design, fabrication, coding and testing that most teams split four or five ways

## Limitations and Next Steps

- **Open-loop aiming:** The turret trusts its step count. Encoders or a camera could confirm where the laser actually lands.
- **Gear slack:** Software compensation helps, but low-backlash gears or a belt drive would fix it at the source.
- **Calibration:** Aligning on one target corrects offset, not scale. Calibrating on two or more targets could correct both.

## What We Used

- **Microcontroller:** ESP32-C3 SuperMini running MicroPython
- **Electronics:** 74HC595 shift register, ULN2803 Darlington array, 2N7000 MOSFET, custom KiCad PCB
- **Motion:** 2 × 28BYJ-48 stepper motors
- **Communication:** HiveMQ MQTT broker, MQTT.js browser dashboard
- **Fabrication:** 3D-printed structure, hand-soldered PCB
- **Tools:** Thonny, KiCad, MQTT Explorer, AI-assisted development

## Gallery

![The final turret from the front, showing the pan-tilt head, laser holder and custom PCB](/images/laser-turret/final_turret.jpg)
*The final turret: 3D-printed pan-tilt head, laser holder, custom PCB and the base that houses the battery*

![The final turret from the side, showing the laser holder on the tilt arm and the motor wiring](/images/laser-turret/final_turret_side.jpg)
*Side view: the laser holder on the altitude arm, above the azimuth motor housing*

## Acknowledgments

Thank you to my teammate, Diane Enyi, for taking on a project built for a team of four or five with just the two of us. Every hour of soldering, printing, debugging and testing paid off on competition day.
