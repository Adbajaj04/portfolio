---
title: "Vacuum Redesign Project"
date: 2026-12-21
description: "Redesigned the impeller of a commercial handheld vacuum cleaner. On a custom PVC test bench, the final 12-blade design produced 31.4% more Air Watts than the original."
tags:
  - Product Design and Development Process
  - SolidWorks
  - 3D Printing
  - Fabrication
  - Prototyping
  - Testing
  - Design for Assembly

cover:
  image: "/images/vacuum_redesign/impellersld1.jpg"
  alt: "SolidWorks model of the redesigned 12-blade impeller for a handheld vacuum cleaner"
  caption: "SolidWorks model of the redesigned 12-blade impeller"
---

## Introduction

Our team redesigned the impeller in a commercial handheld vacuum cleaner, the BLACK+DECKER Dustbuster. The impeller is the spinning component that moves air through the vacuum and creates its suction. Our final design increased the blade count from 9 to 12 and produced **31.4% more Air Watts** than the original in our test rig, at an estimated added cost of about $0.02 per unit.

**My role:** I proposed the impeller redesign and designed the test bench from scratch, then built it with some help from teammates.

![Original vacuum](/images/vacuum_redesign/vacuum1.jpg)

## Understanding the Vacuum

Before changing anything, we worked out how the vacuum operated and how air moves through it. That left three main options: the battery, the airflow channels, and the impeller. Battery changes were outside the project rules, and we considered reworking the airflow channels too simple for the scope of the project. I proposed the impeller because it offered a more substantial engineering challenge and directly affects both airflow and pressure.

![Original impeller](/images/vacuum_redesign/impeller_original.jpg)

## Designing the Test Bench

We removed the motor from the vacuum, and I designed a bench for comparing impellers outside the original housing. It was a PVC pipe capped at both ends:

- **Inlet cap:** A single hole to let air in.
- **Outlet cap:** Multiple holes to let air out.
- **Pressure gauge:** Inserted into the pipe to take pressure readings.
- **Anemometer:** Used to measure air velocity.

![PVC test bench](/images/vacuum_redesign/testbench.jpg)

## Impeller Designs

We modeled the impellers in SolidWorks and 3D-printed them in PETG on a QIDI Q2. We compared the original 9-blade impeller with four variations:

- **Blade angle:** One version with a smaller angle and one with a bigger angle.
- **Blade count:** One version with fewer blades and one with more blades (12).

![Impeller cross-sectional drawing](/images/vacuum_redesign/impellercrosssections.jpg)
![3D-printed impeller prototypes](/images/vacuum_redesign/prototypes.jpg)
![3D-printed impeller prototypes, second view](/images/vacuum_redesign/prototypes2.jpg)

## Testing and Results

We compared the designs using Air Watts, which is pressure multiplied by volumetric airflow. It captures both in a single measure of performance.

| Impeller | Velocity (m/s) | Pressure (Pa) | Airflow (L/s) | Air Watts | Change in Air Watts |
|---|---|---|---|---|---|
| Original (9 blades) | 2.1 | 317 | 1.47 | 0.466 | N/A |
| Smaller angle | 2.3 | 338 | 1.61 | 0.543 | +16.7% |
| Bigger angle | 2.6 | 331 | 1.82 | 0.602 | +29.2% |
| Fewer blades | 2.1 | 303 | 1.47 | 0.446 | -4.4% |
| **More blades (12)** | **2.7** | **324** | **1.89** | **0.612** | **+31.4%** |

Every variation except the one with fewer blades outperformed the original. The smaller angle gave the largest pressure increase (6.5%), but the 12-blade impeller had the largest gains in both air velocity (28.6%) and Air Watts, so we chose it as the final design.

## Cost and Manufacturing

I also looked at what the new impeller would mean for production:

| Cost factor | Estimated change per unit |
|---|---|
| Tooling: $10,000 mold insert over 500,000 units (assumed) | +$0.02 |
| Material: 0.25 g of additional ABS (production material) | Less than $0.001 |
| Processing, assembly, motor, and battery | About $0 |
| **Total** | **About $0.02** |

The redesign wouldn't change the assembly process. The impeller is still a single part that presses straight onto the motor shaft, with a chamfered bore for alignment and only one way to attach it. Because the new and original impellers look nearly identical, I recommended a molded revision mark or a different resin color to prevent mix-ups.

## Limitations and Next Steps

- **Motor current and runtime:** More blades may draw more current and shorten battery life, which we didn't measure.
- **Repeat testing:** The 12-blade and bigger-angle designs performed similarly, so repeated trials would help confirm the difference.
- **Combined design:** More blades and a bigger angle both improved performance, so a version with both is worth testing.
- **Durability:** The impeller would need fatigue testing at operating speed and drop testing before production.

## What We Used

- **CAD:** SolidWorks
- **Printer:** QIDI Q2
- **Material:** PETG
- **Test bench:** PVC pipe and end caps, with the vacuum's original motor
- **Measurement:** Anemometer and pressure gauge
