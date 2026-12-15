---
layout: project
title: Wind Turbine Blade Design
description: Aerodynamic design, CAD, fabrication, and wind tunnel testing of a small-scale turbine blade (MAE 4272)
technologies: [Fusion 360, Excel, LabVIEW, Wind Tunnel Testing, Blade Element Aerodynamics]
image: /assets/images/blade-design/blade-cad.png
imagealt: Fusion 360 model of the final tapered, twisted NACA 4412 turbine blade
---

*Team project, MAE 4272 (Cornell University). Team: Adam Gelb, Natalie Kaplan, Elijah Feist, Ryan Xie.*

### Project Overview
Our four-person team was asked to design, build, and test a small wind turbine blade that produces as much shaft power as possible at a target condition of 4 m/s wind and 1600 RPM. The blade had to fit inside the wind tunnel (span no more than 6 in, axial clearance under 2 in) and mount on a standard hub. Its loads also had to stay within the limits of the torque brake used for measurement (5 oz-in, 2 W). The goal was to beat the best blades from an earlier lab, which we used as a baseline.

### Design Process
We started by looking for trends in the earlier lab's power curves. Cambered blades did better than symmetric ones, twisted blades did better than untwisted ones, and the untapered blade did best overall. Based on that, we chose a cambered NACA 4412 airfoil, a 5.75 in span, and a light 0.60 taper ratio. We then split the blade into 20 spanwise sections. For each one, we calculated the chord and the pitch angle needed to hold a 6° angle of attack (the airfoil's best lift-to-drag point) at the design condition. The resulting geometry table went from Excel into Fusion 360, where each section was lofted into a solid blade and attached to the hub. The blade was then fabricated for testing.

![Fabricated blade]({{ "/assets/images/blade-design/fabricated-blade.jpg" | relative_url }}){: .inline-image-r style="width: 160px"}

### Testing Summary
We tested the rotor in a wind tunnel at 3, 4, and 5 m/s. Wind speed came from a Pitot-static tube, and LabVIEW recorded rotor RPM and brake torque. At each wind speed, we raised the brake voltage in 0.5 V steps to load the rotor down, which gave a full power-vs-RPM curve. Shaft power was calculated from torque and rotational speed, and invalid readings were filtered out. The blade produced **0.46 W at the 4 m/s / 1600 RPM design point**. Its best recorded output was **1.91 W at 5 m/s**, about **2.9× the best baseline blade**. The 5 m/s run had to stop when the brake reached its 2 W heat limit, so the blade's true peak is likely even higher. The data also showed that power peaked below the 1600 RPM target. That points to clear next steps: picking the taper ratio more rigorously and adding tip/hub losses to the load model.

![Power vs. RPM at 3, 4, and 5 m/s]({{ "/assets/images/blade-design/power-vs-rpm.png" | relative_url }})

### My Contribution
I worked on the data analysis and wrote the Results and Discussion section of the report. I processed the raw wind tunnel data into power-vs-RPM curves for each wind speed and found the peak and design-point performance. I then compared the results to our predictions and the baseline blades. This included explaining why measured torque fell far below the predicted value (unmodeled tip/hub losses, rig friction, and a fixed-Reynolds-number assumption) and identifying where the design could improve.
