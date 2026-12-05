---
title: CV
description: "Curriculum vitae and academic profile of Johnson Haoran Ji."
permalink: /cv/
hide_title: true
---

<link rel="stylesheet" href="{{ '/assets/css/cv.css' | relative_url }}">

<div class="cv-header" style="text-align: center;">
  <h1>Haoran (Johnson) Ji</h1>
  <p>
    Toronto, ON |
    (+1) 647-564-1191 |
    <a href="mailto:johnsonji0602@gmail.com">johnsonji0602@gmail.com</a> | <a href="https://albert-ludwig.github.io/">Personal Website</a>
  </p>
  <p><a href="{{ '/assets/files/johnson-ji-cv.pdf' | relative_url }}" download>Download CV (PDF)</a></p>
</div>

## EDUCATION

**McMaster University**

- B. Eng in Mechatronics Engineering
- Sep 2023 – Apr 2027 (Expected)
- CGPA: 3.94/4.0

## RESEARCH INTERESTS & SKILLS

Robotics, mobile manipulation, and optimization.<br>
ROS 2, Python, C++, PyTorch, and simulation.

## INDUSTRIAL & RESEARCH EXPERIENCES

<div class="cv-experience-heading">
  <h3 class="cv-experience-line"><span>Autonomous Robotics &amp; Convex Optimization (ARCO) Lab, McMaster University</span><span class="cv-experience-separator"> · </span><span class="cv-experience-detail cv-experience-date">September 2026 – Present</span></h3>
  <div class="cv-experience-line"><em>Undergraduate Research Assistant</em><span class="cv-experience-separator"> · </span><em class="cv-experience-detail">Hamilton, ON, Canada</em></div>
</div>

- _Supervisor: Dr. Matthew Giamou_

_WELL-E: Gaussian Process-Based Informative Path Planning for Environmental Reconstruction_

- Developed a spatiotemporal Gaussian process (GP) to reconstruct changing temperature fields from sparse robot measurements, fitting its kernel to 6,448 field measurements.
- Implemented Generalized Recursive Greedy (GRG) to score candidate routes by the expected information gain from samples taken along each path, while reserving time to return to base.
- Integrated the planner with Nav2 in ROS 2 and Gazebo, enabling a simulated Bunker Mini to collect measurements while moving and use them to update the GP posterior and replan the remaining route.

<div class="cv-experience-heading">
  <h3 class="cv-experience-line"><span>Autonomous Systems Laboratory, University of Waterloo</span><span class="cv-experience-separator"> · </span><span class="cv-experience-detail cv-experience-date">May 2026 – August 2026</span></h3>
  <div class="cv-experience-line"><em>Autonomous Robotics &amp; Systems Research Co-op (Rising Stars Program)</em><span class="cv-experience-separator"> · </span><em class="cv-experience-detail">Waterloo, ON, Canada</em></div>
</div>

- _Supervisor: Prof. Stephen L. Smith_

_Diffusion-Based Social Navigation for a Clearpath Jackal_

- Implemented an end-to-end autonomous point-to-point navigation system for a Clearpath Jackal by extending and integrating an existing diffusion-based social-navigation policy into a modular ROS 2 Humble stack; the robot accepted a target pose, continuously generated and executed obstacle-avoiding motion commands from live odometry, LiDAR, occupancy-map, and pedestrian observations, and navigated to the goal without manual teleoperation. Implemented the policy-to-control interface and integrated acados trajectory projection to convert policy outputs into constrained linear and angular velocity commands, with watchdog, stale-data, emergency-stop, and LiDAR collision safeguards.
- Built dynamic pedestrian scenarios in HuNavSim and Gazebo and RViz diagnostics to evaluate goal reaching, pedestrian avoidance, path efficiency, oscillation, and overshoot; tuned control timing and limits from closed-loop tests.
- Ported the full stack from ROS 2 Jazzy and Ubuntu 24.04 to ROS 2 Humble and Ubuntu 22.04, and created reproducible GPU-enabled Docker/WSL launch, configuration, and recovery workflows for simulation and hardware experiments. Deployed the end-to-end pipeline on a physical Clearpath Jackal at Waterloo RoboHub, integrating saved-map localization, RGB-D person detection, live LiDAR, TF, and the hardware velocity-command interface; validated goal reaching by stopping 0.249 m from the target within a 0.25 m tolerance.

Second author of SoGuDiff, an arXiv preprint on diffusion-based social navigation and real-robot deployment (arXiv:2609.30560, 2026).

<div class="cv-experience-heading">
  <h3 class="cv-experience-line"><span>B&amp;R Industrial Automation (ABB)</span><span class="cv-experience-separator"> · </span><span class="cv-experience-detail cv-experience-date">May 2025 – August 2025</span></h3>
  <div class="cv-experience-line"><em>Automation Engineering Intern</em><span class="cv-experience-separator"> · </span><em class="cv-experience-detail">Shanghai, China</em></div>
</div>

- Contributed to the design and implementation of a delta robotic-arm control system in Automation Studio and SceneView, including kinematic modeling, joint-motion control, and task-level coordination; developed a MappView HMI for real-time state visualization, parameter tuning, motion triggering, and system monitoring.
- Developed a Python application for real-time OPC UA data acquisition and analysis, integrating live visualization, curve fitting, and diagnostic charts to support industrial-system monitoring and performance evaluation.
- Built a domain-specific LLM question-answering assistant using Dify, Python, and retrieval-augmented generation (RAG); implemented knowledge-base preprocessing, indexing, and retrieval, and integrated nonlinear curve-fitting and data-modeling functions.

<div class="cv-experience-heading">
  <h3 class="cv-experience-line"><span>McMaster University</span><span class="cv-experience-separator"> · </span><span class="cv-experience-detail cv-experience-date">February 2024 – June 2024</span></h3>
  <div class="cv-experience-line"><em>Undergraduate Research Assistant in Image Processing</em><span class="cv-experience-separator"> · </span><em class="cv-experience-detail">Hamilton, ON, Canada</em></div>
</div>

- _Supervisor: Dr. Jun Chen_

Machine-Learning-Based RAW Image Deblurring

- Investigated Python-based machine-learning methods for RAW image deblurring, focusing on compensating for motion blur and image degradation while preserving sensor-level information.
- Developed preprocessing pipelines for RAW data, including normalization, noise handling, and format conversion for model training.
- Evaluated reconstruction quality using quantitative image-quality metrics, visualized experimental results, and contributed to iterative model refinement.

## PUBLICATIONS

**Christian Schaible, Haoran Ji, Yash Vardhan Pant, and Stephen L. Smith.**\
“SoGuDiff: Socially Guided Diffusion for Steerable, Norm-Grounded Robot Navigation.”\
*Submitted to IEEE Robotics and Automation Letters (RA-L), currently under review, 2026.*\
[arXiv:2609.30560](https://arxiv.org/abs/2609.30560?utm_source=chatgpt.com)

## AWARDS

<div class="cv-award">
  <div class="cv-award-line"><strong>University (Senate) Scholarship</strong><span class="cv-award-separator"> · </span><span class="cv-award-detail">September 2026</span></div>
  <div class="cv-award-line"><em>McMaster University</em><span class="cv-award-separator"> · </span><em class="cv-award-detail">Hamilton, ON</em></div>
  <ul><li>Awarded $800 to the top 300 students university-wide (top 1%).</li></ul>
</div>

<div class="cv-award">
  <div class="cv-award-line"><strong>Rising Star Program Research Award</strong><span class="cv-award-separator"> · </span><span class="cv-award-detail">February 2026</span></div>
  <div class="cv-award-line"><em>University of Waterloo Engineering</em><span class="cv-award-separator"> · </span><em class="cv-award-detail">Waterloo, ON</em></div>
  <ul><li>Research award valued at $16,000.</li></ul>
</div>

<div class="cv-award">
  <div class="cv-award-line"><strong>Dean's List Honor Roll</strong><span class="cv-award-separator"> · </span><span class="cv-award-detail">April 2024</span></div>
  <div class="cv-award-line"><em>McMaster University</em><span class="cv-award-separator"> · </span><em class="cv-award-detail">Hamilton, ON</em></div>
  <ul><li>Recognized in the 2023–24, 2024–25, and 2025–26 academic years.</li></ul>
</div>

<div class="cv-award">
  <div class="cv-award-line"><strong>Golden Key Association Honor</strong><span class="cv-award-separator"> · </span><span class="cv-award-detail">April 2024</span></div>
  <div class="cv-award-line"><em>Golden Key Association</em><span class="cv-award-separator"> · </span><em class="cv-award-detail">Hamilton, ON</em></div>
  <ul><li>Ranked in the top 5% of the department in the 2023–24, 2024–25, and 2025–26 academic years.</li></ul>
</div>

<div class="cv-award">
  <div class="cv-award-line"><strong>McMaster Engineering Entrance Scholarship</strong><span class="cv-award-separator"> · </span><span class="cv-award-detail">September 2023</span></div>
  <div class="cv-award-line"><em>McMaster University Engineering</em><span class="cv-award-separator"> · </span><em class="cv-award-detail">Hamilton, ON</em></div>
  <ul><li>Awarded $3,000 for outstanding entering grades.</li></ul>
</div>
