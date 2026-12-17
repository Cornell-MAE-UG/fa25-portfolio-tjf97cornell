---
layout: default
title: Theresa Franklin - 4272
permalink: /4272/
---

## 3780 Mechatronics Competition

<!-- <center>
  <iframe
    width="560"
    height="315"
    src="https://www.youtube.com/embed/sJ50fItfoO8"
    title="
Group Yoyo Fluid Mechanical Dissection"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
    allowfullscreen>
  </iframe>
</center> -->

Project Overview

As part of Cornell University’s MAE 4272 (Mechanical Engineering Design) course, my four-person team designed, modeled, and experimentally tested a 3D-printed small horizontal-axis wind turbine rotor for the Big Blue wind tunnel. Our objective was to maximize mechanical shaft power extraction within strict hardware and test-section constraints: a 2 W power limit and 3.5 N·cm torque limit on the B5z magnetic-particle brake, a 6-inch maximum blade radius (7-inch total radius with the hub), a 2-inch maximum axial extent, and a 2000 RPM operating speed cap.   
Design Process & Modeling

Using empirical data from prior wind tunnel lab tests (Lab 4) alongside a custom MATLAB blade element theory model, we selected a three-blade, tapered, and twisted NACA 4412 configuration operating at a design freestream velocity of 5.3 m/s and a tip-speed ratio (TSR) of 5 (~1423 RPM). We implemented a linearly tapering chord distribution ($C(r) = 0.025 - 0.1(r - 0.0254)\text{ m}$) to keep root bending stress low (0.132 MPa calculated peak) while maintaining a manufacturable tip chord. Initially, we targeted a constant $5^\circ$ angle of attack to maximize the lift-to-drag ratio, but because our model predicted power exceeding the 2 W brake specification, we adjusted the spanwise twist to maintain a constant $2^\circ$ angle of attack—bringing the predicted output to 1.95 W at 1.31 N·cm.   Experimental Testing & ResultsWe tested the rotor in the Big Blue wind tunnel using a Pitot tube and pressure transducer to set wind speeds, sweeping the B5z magnetic-particle brake voltage in 0.25 V increments from free-running to stall across 3.5, 4.2, and 5.2–5.3 m/s. At 5.3 m/s, the rotor achieved a peak measured power of 0.533 W at 1859 RPM (TSR 6.4, 0.27 N·cm torque, $C_P = 0.060$)—roughly 73% below the idealized 1.95 W model prediction—and stalled before reaching the 1423 RPM design point while free-spinning up to 3114 RPM. Although the blade did not hit the 2 W target, it satisfied all size, structural, torque (0.29 N·cm max), and loaded speed constraints with zero failures. Comparing the model to test data gave us a clear engineering takeaway: idealized models overpredict small-scale performance without low-Reynolds-number corrections, wake/3D losses, startup margin, and free-spin checks.   

My Contribution

Working with my group of 3 others, we split responsibilities within matlab development, validation, presentation and post analysis. All tasks were shared with all members, but my emphasis was on the post analysis and future design corrections.