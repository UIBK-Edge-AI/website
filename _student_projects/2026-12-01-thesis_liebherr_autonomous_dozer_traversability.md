---
title: "Autonomous Dozer: Traversability Evaluation during Material Transport"
collection: _student_projects
authors: "N/A"
supervisor: " "
permalink:
status: open
degree: 'Bachelor/Master'
layout: single
---

**Contact Person:** **Martin Sereinig**, Software Developer, Liebherr-Werk Telfs GmbH  
**Email:** **[Martin.Sereinig@liebherr.com](mailto:Martin.Sereinig@liebherr.com)**  
**Phone:** **+43 (50809) 61-00**

## Abstract 

Liebherr-Werk Telfs GmbH is developing an autonomous crawler dozer and seeks a robust method to assess terrain traversability while the machine transports material. This thesis develops and evaluates a concept for traversability assessment in two typical scenarios: pushing down a hill and pushing material within a slot. The core of the work is the analysis of 3D point clouds, the detection of traversability-relevant terrain features such as edges, holes, and obstacles, and the continuous comparison between the current terrain state (as-is) and a predefined target state (to-be).

The student will review the literature on traversability analysis, terrain modelling, point cloud processing, and autonomous earthmoving machines, and analyse the traversability requirements of both scenarios. Based on this, a concept for detecting and evaluating drivable areas will be designed, implemented, and prototypically validated in the existing ROS 2 development environment. The work includes importing and processing existing 3D map and target data (e.g., in LandXML format), comparing the map data with the target data, and permanently matching the as-is state from the LOMA point cloud against the to-be state from the imported 3D data. The system shall derive meaningful status feedback on current traversability and detected deviations and visualise detected areas, edges, holes, obstacles, and as-is/to-be deviations. The results serve as a foundation for the downstream push planning of the autonomous dozer and the safe execution of material transport.

The thesis offers access to a real test machine, an existing ROS 2 development environment, and close supervision by the company's engineering department. It may be combined with an internship.

### Requirements

- Ongoing Bachelor's or Master's studies in Computer Science, Robotics, Mechatronics, Automation Engineering, or a related field
- Good software development skills in C++ and/or Python
- Experience with ROS 2 and Ubuntu Linux is an advantage
- Interest in autonomous mobile machinery, 3D point cloud processing, and algorithmic planning
- System understanding, a structured approach, and independent working style

### Keywords: 

Autonomous Earthmoving, Traversability Analysis, 3D Point Clouds, Terrain Modelling, LandXML, ROS 2
